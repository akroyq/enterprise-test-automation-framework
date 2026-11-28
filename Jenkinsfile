// ==============================================================================
// Jenkins Declarative Pipeline: Enterprise Insurance Claims Platform
// ==============================================================================
// Unified CI/CD Lifecycle (Auto-detects QA vs PRODUCTION by branch/tag):
//   - QA Mode (qa branch or DEPLOY_TARGET=QA):
//       1. Build & Compile all Maven modules
//       2. Run Python FastAPI (pytest) & Java Core (TestNG) unit tests
//       3. Verify Live QA health (or start a local FastAPI fallback on port 8000)
//       4. Run REST Assured API regression suite against QA
//       5. Run Selenium Headless Chrome UI suite against QA
//   - PRODUCTION Mode (main branch, v* tags, or DEPLOY_TARGET=PRODUCTION):
//       1-4. Run Build, Unit Tests, and QA Pre-flight API verification
//       6.   Pause at Human Approval Gate ('Approve & Deploy' by sumansingh)
//       7.   Trigger Production deployment (if hook set) & poll /docs health
//       8.   Run Production API & UI Smoke Sanity Gate (testng-smoke.xml)
// ==============================================================================

pipeline {
    // Run on any available Jenkins agent (on our setup, the EC2 controller node)
    agent any

    options {
        // Retain only the last 10 builds to conserve disk space on EC2
        buildDiscarder(logRotator(numToKeepStr: '10'))
        // Prevent parallel builds so t3.micro (1 GB RAM) does not run out of memory
        disableConcurrentBuilds()
        // Prefix console output lines with timestamps for easier debugging
        timestamps()
    }

    // Build parameters shown under "Build with Parameters" in the Jenkins UI
    parameters {
        choice(
            name: 'DEPLOY_TARGET',
            choices: ['AUTO', 'QA', 'PRODUCTION'],
            description: 'AUTO = QA on qa branch, PRODUCTION on main/tags | Or force QA / PRODUCTION'
        )
        string(
            name: 'RELEASE_VERSION',
            defaultValue: 'v1.3.0',
            description: 'Release version label (used for Production release tracking)'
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

    // Default environment variables available across all pipeline stages
    environment {
        DEFAULT_QA_URL   = 'https://insurance-claims-demo.onrender.com'
        DEFAULT_PROD_URL = 'https://insurance-claims-prod.onrender.com'
        ENV              = 'QA'
        BROWSER          = 'chrome'
        HEADLESS         = 'true'
    }

    stages {
        // ----------------------------------------------------------------------
        // Stage 0: Determine effective target (QA vs PRODUCTION)
        // ----------------------------------------------------------------------
        stage('0. Resolve Pipeline Mode') {
            steps {
                script {
                    def branch = (env.GIT_BRANCH ?: '').toLowerCase()
                    if (params.DEPLOY_TARGET == 'AUTO') {
                        if (branch.endsWith('/main') || branch == 'main' || branch.contains('tags/') || branch.startsWith('v')) {
                            env.EFFECTIVE_TARGET = 'PRODUCTION'
                        } else {
                            env.EFFECTIVE_TARGET = 'QA'
                        }
                    } else {
                        env.EFFECTIVE_TARGET = params.DEPLOY_TARGET
                    }
                    echo "Branch=${env.GIT_BRANCH ?: 'N/A'} | Effective Mode=${env.EFFECTIVE_TARGET}"
                }
            }
        }

        // ----------------------------------------------------------------------
        // Stage 1: Compile all Maven modules without executing tests yet
        // ----------------------------------------------------------------------
        stage('1. Checkout & Build Modules') {
            steps {
                echo 'Compiling all Maven modules (automation-core, api-restassured, ui-selenium)...'
                sh 'mvn clean test-compile -B -f automation/pom.xml'
            }
        }

        // ----------------------------------------------------------------------
        // Stage 2: Fast Unit Tests (Python microservice + Java core utilities)
        // ----------------------------------------------------------------------
        stage('2. Unit Tests (Python & Java Core)') {
            steps {
                echo 'Running FastAPI Python unit tests (pytest) inside an isolated .venv...'
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -q -r demo-app/requirements.txt
                    .venv/bin/pytest demo-app/test_app_unit.py -v
                '''

                echo 'Running Java Core Framework unit tests (TestNG)...'
                sh 'mvn test -B -f automation/pom.xml -pl automation-core'
            }
        }

        // ----------------------------------------------------------------------
        // Stage 3: Health-check remote QA; launch local FastAPI fallback if down
        // ----------------------------------------------------------------------
        stage('3. Resolve QA Environment') {
            steps {
                script {
                    // Use custom URL only when running in QA mode and parameter is non-empty
                    def qaUrl = (env.EFFECTIVE_TARGET == 'QA' && params.TARGET_ENV_URL?.trim())
                        ? params.TARGET_ENV_URL.trim()
                        : env.DEFAULT_QA_URL
                    qaUrl = qaUrl.replaceAll('/+$', '')

                    // Exit code 0 = remote QA healthy; exit code 2 = unreachable -> start fallback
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

        // ----------------------------------------------------------------------
        // Stage 4: Execute REST Assured API suite against resolved QA URL
        // ----------------------------------------------------------------------
        stage('4. REST Assured API Suite (QA)') {
            steps {
                sh 'BASE_URL="${TARGET_QA_URL}" ENV=QA mvn test -B -f automation/pom.xml -pl api-restassured -am'
            }
        }

        // ----------------------------------------------------------------------
        // Stage 5: Execute Selenium Headless Chrome UI tests (QA mode only)
        // ----------------------------------------------------------------------
        stage('5. Selenium UI Suite (QA Headless Chrome)') {
            when {
                expression { return params.RUN_UI_TESTS && env.EFFECTIVE_TARGET == 'QA' }
            }
            steps {
                sh 'BASE_URL="${TARGET_QA_URL}" ENV=QA mvn test -B -f automation/pom.xml -pl ui-selenium -am'
            }
        }

        // ----------------------------------------------------------------------
        // Stage 6: Manual Human Approval Gate (Production mode only)
        // ----------------------------------------------------------------------
        stage('6. Human Approval Gate (Production)') {
            when {
                expression { return env.EFFECTIVE_TARGET == 'PRODUCTION' }
            }
            steps {
                script {
                    // Pauses up to 24h until 'sumansingh' clicks "Approve & Deploy"
                    timeout(time: 24, unit: 'HOURS') {
                        def approver = input(
                            id: 'prod-approval',
                            message: "Approve Production Deployment for ${params.RELEASE_VERSION}?",
                            ok: 'Approve & Deploy',
                            submitter: 'sumansingh',
                            submitterParameter: 'APPROVED_BY'
                        )
                        echo "Production deployment approved by: ${approver}"
                    }
                }
            }
        }

        // ----------------------------------------------------------------------
        // Stage 7: Trigger Production Deployment & Poll Readiness
        // ----------------------------------------------------------------------
        stage('7. Production Deploy & Health Check') {
            when {
                expression { return env.EFFECTIVE_TARGET == 'PRODUCTION' }
            }
            steps {
                script {
                    def prodUrl = (params.TARGET_ENV_URL?.trim()) ? params.TARGET_ENV_URL.trim() : env.DEFAULT_PROD_URL
                    prodUrl = prodUrl.replaceAll('/+$', '')
                    env.TARGET_PROD_URL = prodUrl

                    echo "Deploying ${params.RELEASE_VERSION} to Production at ${prodUrl}..."

                    // Trigger Render Deploy Hook only if configured via Jenkins Credentials/Env (never hardcoded)
                    sh '''
                        if [ -n "${RENDER_PROD_DEPLOY_HOOK:-}" ]; then
                            echo "Triggering Render Production Deploy Hook..."
                            curl -s -X POST "${RENDER_PROD_DEPLOY_HOOK}"
                        else
                            echo "Proceeding with authorized release ${RELEASE_VERSION} (no deploy hook env set)."
                        fi
                    '''

                    // Poll Production /docs endpoint up to 90s (30 attempts * 3s)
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

        // ----------------------------------------------------------------------
        // Stage 8: Post-Deployment Production Smoke Sanity Gate
        // ----------------------------------------------------------------------
        stage('8. Production Smoke Sanity Gate') {
            when {
                expression { return env.EFFECTIVE_TARGET == 'PRODUCTION' }
            }
            steps {
                // Run lightweight API smoke tests against Production
                sh 'BASE_URL="${TARGET_PROD_URL}" ENV=Production mvn test -B -f automation/pom.xml -pl api-restassured -am -DsuiteXmlFile=src/test/resources/testng-smoke.xml'
                // Run lightweight UI smoke tests against Production if enabled
                script {
                    if (params.RUN_UI_TESTS) {
                        sh 'BASE_URL="${TARGET_PROD_URL}" ENV=Production mvn test -B -f automation/pom.xml -pl ui-selenium -am -DsuiteXmlFile=src/test/resources/testng-smoke.xml'
                    }
                }
            }
        }
    }

    // --------------------------------------------------------------------------
    // Post-Build Actions: Always clean up fallback server & archive test reports
    // --------------------------------------------------------------------------
    post {
        always {
            // Stop local fallback FastAPI server if it was started during Stage 3
            sh '''
                if [ -f app_fallback.pid ]; then
                    kill $(cat app_fallback.pid) || true
                    rm -f app_fallback.pid
                fi
            '''
            // Publish TestNG Surefire XML results in Jenkins UI
            junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
            // Archive ExtentReports HTML, Surefire logs, and failure screenshots
            archiveArtifacts artifacts: '**/target/extent-reports/**, **/target/surefire-reports/**, **/target/screenshots/**', allowEmptyArchive: true
        }
        success {
            echo "Jenkins Pipeline (${env.EFFECTIVE_TARGET ?: params.DEPLOY_TARGET}) PASSED!"
        }
        failure {
            echo "Jenkins Pipeline (${env.EFFECTIVE_TARGET ?: params.DEPLOY_TARGET}) FAILED! Check archived ExtentReports and Surefire logs."
        }
    }
}
