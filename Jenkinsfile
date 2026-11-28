// ==============================================================================
// Jenkins Declarative Pipeline: Enterprise CI & QA Quality Gate
// ==============================================================================
// Runs on pushes/merges to the 'qa' branch:
//   1. Build & Compile all Maven modules
//   2. Run Python FastAPI (pytest) & Java Core (TestNG) unit tests
//   3. Verify Live QA health (or start a local FastAPI fallback on port 8000)
//   4. Run REST Assured API regression suite against QA
//   5. Run Selenium Headless Chrome UI suite against QA
// ==============================================================================

pipeline {
    // Run on any available Jenkins agent (EC2 controller node)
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
        string(
            name: 'TARGET_ENV_URL',
            defaultValue: '',
            description: 'Optional custom QA Base URL (leave empty for default QA URL)'
        )
        booleanParam(
            name: 'RUN_UI_TESTS',
            defaultValue: true,
            description: 'Execute Selenium Headless Chrome UI tests'
        )
    }

    // Default environment variables available across all pipeline stages
    environment {
        DEFAULT_QA_URL = 'https://insurance-claims-demo.onrender.com'
        ENV            = 'QA'
        BROWSER        = 'chrome'
        HEADLESS       = 'true'
    }

    stages {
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
                    def qaUrl = (params.TARGET_ENV_URL?.trim())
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
                            JENKINS_NODE_COOKIE=dontKillMe nohup .venv/bin/uvicorn app:app --app-dir demo-app --host 127.0.0.1 --port 8000 > app_fallback.log 2>&1 &
                            echo $! > app_fallback.pid
                            sleep 3
                            curl -sf http://127.0.0.1:8000/docs > /dev/null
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
        // Stage 5: Execute Selenium Headless Chrome UI tests against QA
        // ----------------------------------------------------------------------
        stage('5. Selenium UI Suite (QA Headless Chrome)') {
            when {
                expression { return params.RUN_UI_TESTS }
            }
            steps {
                sh 'BASE_URL="${TARGET_QA_URL}" ENV=QA mvn test -B -f automation/pom.xml -pl ui-selenium -am'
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
            echo 'Jenkins CI/QA Pipeline PASSED!'
        }
        failure {
            echo 'Jenkins CI/QA Pipeline FAILED! Check archived ExtentReports and Surefire logs.'
        }
    }
}
