// ==============================================================================
// Jenkins Declarative Pipeline: Enterprise Insurance Claims Platform
// ==============================================================================
// Replaces GitHub Actions workflows with a unified Jenkins CI/CD pipeline:
//   Stage 1: Build & Compile (Maven multi-module)
//   Stage 2: Fast Unit Tests (Python pytest + Java automation-core TestNG)
//   Stage 3: Resolve Live QA Target (with local FastAPI fallback on port 8000)
//   Stage 4: REST Assured API Suite on Live QA
//   Stage 5: Selenium 4 Headless Chrome UI Suite on Live QA
//   Post:    Cleanup fallback server, archive ExtentReports & Surefire results
// ==============================================================================

pipeline {
    agent any

    options {
        // Keep last 10 builds to save disk space on EC2
        buildDiscarder(logRotator(numToKeepStr: '10'))
        // Prevent parallel runs from exhausting t3.micro RAM
        disableConcurrentBuilds()
        timestamps()
    }

    parameters {
        string(
            name: 'TARGET_ENV_URL',
            defaultValue: '',
            description: 'Target QA Base URL (leave empty to use DEFAULT_QA_URL)'
        )
        booleanParam(
            name: 'RUN_UI_TESTS',
            defaultValue: true,
            description: 'Execute Selenium Headless Chrome UI tests'
        )
    }

    environment {
        DEFAULT_QA_URL = 'https://insurance-claims-demo.onrender.com'
        ENV            = 'QA'
        BROWSER        = 'chrome'
        HEADLESS       = 'true'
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
                    def resolvedUrl = (params.TARGET_ENV_URL?.trim()) ? params.TARGET_ENV_URL.trim() : env.DEFAULT_QA_URL
                    resolvedUrl = resolvedUrl.replaceAll('/+$', '')

                    def status = sh(
                        script: """
                            python3 -c "
import urllib.request, sys
url = '${resolvedUrl}/docs'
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
                        env.TARGET_QA_URL = resolvedUrl
                    }

                    echo "Using TARGET_QA_URL=${env.TARGET_QA_URL}"
                }
            }
        }

        stage('4. REST Assured API Suite') {
            steps {
                sh 'BASE_URL="${TARGET_QA_URL}" mvn test -B -f automation/pom.xml -pl api-restassured -am'
            }
        }

        stage('5. Selenium UI Suite (Headless Chrome)') {
            when {
                expression { return params.RUN_UI_TESTS }
            }
            steps {
                sh 'BASE_URL="${TARGET_QA_URL}" mvn test -B -f automation/pom.xml -pl ui-selenium -am'
            }
        }
    }

    post {
        always {
            // Stop local fallback FastAPI server if it was started during this build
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
            echo 'Jenkins CI/CD Pipeline PASSED!'
        }
        failure {
            echo 'Jenkins CI/CD Pipeline FAILED! Check archived ExtentReports and Surefire logs.'
        }
    }
}
