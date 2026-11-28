// ==============================================================================
// Jenkins Declarative Pipeline: Enterprise Insurance Claims Platform
// ==============================================================================
// Unified CI/CD Lifecycle:
//   - QA Mode (Default): Build -> Unit Tests -> QA Health/Fallback -> API -> UI
//   - PRODUCTION Mode:   QA Pre-flight -> Human Approval -> Prod Deploy -> Smoke Gate
// ==============================================================================

pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timestamps()
    }

    parameters {
        choice(
            name: 'DEPLOY_TARGET',
            choices: ['QA', 'PRODUCTION'],
            description: 'QA = CI & QA Regression | PRODUCTION = Release with Human Approval Gate'
        )
        string(
            name: 'RELEASE_VERSION',
            defaultValue: 'v1.3.0',
            description: 'Release version label (used for Production release)'
        )
        string(
            name: 'TARGET_ENV_URL',
            defaultValue: '',
            description: 'Optional custom Base URL (leave empty for default QA/Prod URL)'
        )
        booleanParam(
            name: 'RUN_UI_TESTS',
            defaultValue: true,
            description: 'Execute Selenium Headless Chrome UI tests'
        )
    }

    environment {
        DEFAULT_QA_URL   = 'https://insurance-claims-demo.onrender.com'
        DEFAULT_PROD_URL = 'https://insurance-claims-prod.onrender.com'
        ENV              = 'QA'
        BROWSER          = 'chrome'
        HEADLESS         = 'true'
    }

    stages {
        stage('1. Checkout & Build Modules') {
            steps {
                echo 'Compiling all Maven modules (automation-core, api-restassured, ui-selenium)...'
                sh 'mvn clean test-compile -B -f automation/pom.xml'
            }
        }

        stage('2. Unit Tests (Python & Java Core)') {
            steps {
                echo 'Running FastAPI Python unit tests (pytest)...'
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -q -r demo-app/requirements.txt
                    .venv/bin/pytest demo-app/test_app_unit.py -v
                '''

                echo 'Running Java Core Framework unit tests (TestNG)...'
                sh 'mvn test -B -f automation/pom.xml -pl automation-core'
            }
        }

        stage('3. Resolve QA Environment') {
            steps {
                script {
                    def qaUrl = (params.DEPLOY_TARGET == 'QA' && params.TARGET_ENV_URL?.trim())
                        ? params.TARGET_ENV_URL.trim()
                        : env.DEFAULT_QA_URL
                    qaUrl = qaUrl.replaceAll('/+$', '')

                    def status = sh(
                        script: """
                            python3 -c "
import urllib.request, sys
url = '${qaUrl}/docs'
try:
    req = urllib.request.Request(url, headers={'User-Agent': 'Jenkins-CI-HealthCheck/1.0'})
    with urllib.request.urlopen(req, timeout=10) as resp:
        if resp.status == 200:
            print('Live QA ready:', url)
            sys.exit(0)
except Exception as e:
    print('Remote QA unavailable:', e)
    sys.exit(2)
"
                        """,
                        returnStatus: true
                    )

                    if (status == 2) {
                        echo 'Remote QA unavailable. Starting local FastAPI fallback on port 8000...'
                        sh '''
                            nohup .venv/bin/uvicorn app:app --app-dir demo-app --host 127.0.0.1 --port 8000 > app_fallback.log 2>&1 &
                            echo $! > app_fallback.pid
                            sleep 3
                        '''
                        env.TARGET_QA_URL = 'http://localhost:8000'
                    } else if (status != 0) {
                        error("QA health check failed with exit code ${status}")
                    } else {
                        env.TARGET_QA_URL = qaUrl
                    }

                    echo "Using TARGET_QA_URL=${env.TARGET_QA_URL}"
                }
            }
        }

        stage('4. REST Assured API Suite (QA)') {
            steps {
                sh 'BASE_URL="${TARGET_QA_URL}" ENV=QA mvn test -B -f automation/pom.xml -pl api-restassured -am'
            }
        }

        stage('5. Selenium UI Suite (QA Headless Chrome)') {
            when {
                expression { return params.RUN_UI_TESTS && params.DEPLOY_TARGET == 'QA' }
            }
            steps {
                sh 'BASE_URL="${TARGET_QA_URL}" ENV=QA mvn test -B -f automation/pom.xml -pl ui-selenium -am'
            }
        }

        stage('6. Human Approval Gate (Production)') {
            when {
                expression { return params.DEPLOY_TARGET == 'PRODUCTION' }
            }
            steps {
                script {
                    def approver = input(
                        id: 'prod-approval',
                        message: "Approve Production Deployment for ${params.RELEASE_VERSION}?",
                        ok: 'Approve & Deploy',
                        submitterParameter: 'APPROVED_BY'
                    )
                    echo "Production deployment approved by: ${approver}"
                }
            }
        }

        stage('7. Production Deploy & Health Check') {
            when {
                expression { return params.DEPLOY_TARGET == 'PRODUCTION' }
            }
            steps {
                script {
                    def prodUrl = (params.TARGET_ENV_URL?.trim()) ? params.TARGET_ENV_URL.trim() : env.DEFAULT_PROD_URL
                    prodUrl = prodUrl.replaceAll('/+$', '')
                    env.TARGET_PROD_URL = prodUrl

                    echo "Deploying ${params.RELEASE_VERSION} to Production at ${prodUrl}..."

                    // Trigger Render Deploy Hook if configured as a Jenkins global env/credential
                    sh '''
                        if [ -n "${RENDER_PROD_DEPLOY_HOOK:-}" ]; then
                            echo "Triggering Render Production Deploy Hook..."
                            curl -s -X POST "${RENDER_PROD_DEPLOY_HOOK}"
                        else
                            echo "Proceeding with authorized release ${RELEASE_VERSION} (no deploy hook env set)."
                        fi
                    '''

                    sh """
                        python3 -c "
import urllib.request, time, sys
url = '${prodUrl}/docs'
for attempt in range(1, 31):
    try:
        req = urllib.request.Request(url, headers={'User-Agent': 'Jenkins-Prod-Bot/1.0'})
        with urllib.request.urlopen(req, timeout=5) as resp:
            if resp.status == 200:
                print(f'Production healthy on attempt {attempt}: {url}')
                sys.exit(0)
    except Exception as e:
        print(f'Waiting for Production ({attempt}/30)...')
        time.sleep(3)
print('Production health check timed out.')
sys.exit(1)
"
                    """
                }
            }
        }

        stage('8. Production Smoke Sanity Gate') {
            when {
                expression { return params.DEPLOY_TARGET == 'PRODUCTION' }
            }
            steps {
                sh 'BASE_URL="${TARGET_PROD_URL}" ENV=Production mvn test -B -f automation/pom.xml -pl api-restassured -am -DsuiteXmlFile=src/test/resources/testng-smoke.xml'
                script {
                    if (params.RUN_UI_TESTS) {
                        sh 'BASE_URL="${TARGET_PROD_URL}" ENV=Production mvn test -B -f automation/pom.xml -pl ui-selenium -am -DsuiteXmlFile=src/test/resources/testng-smoke.xml'
                    }
                }
            }
        }
    }

    post {
        always {
            sh '''
                if [ -f app_fallback.pid ]; then
                    kill $(cat app_fallback.pid) || true
                    rm -f app_fallback.pid
                fi
            '''
            junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
            archiveArtifacts artifacts: '**/target/extent-reports/**, **/target/surefire-reports/**, **/target/screenshots/**', allowEmptyArchive: true
        }
        success {
            echo "Jenkins Pipeline (${params.DEPLOY_TARGET}) PASSED!"
        }
        failure {
            echo "Jenkins Pipeline (${params.DEPLOY_TARGET}) FAILED! Check archived ExtentReports and Surefire logs."
        }
    }
}
