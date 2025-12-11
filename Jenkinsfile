pipeline {
    agent any

    triggers {
        pollSCM('H/4 * * * *')
    }

    stages {

        /* ----------------------------------------------------------
           Stage 1: Release Environment
        ----------------------------------------------------------- */
        stage('1062224V-S1') {
            steps {
                echo "1062224V-S1: Release environment is ready."
            }
        }

        /* ----------------------------------------------------------
           Stage 2: Release Window Check
        ----------------------------------------------------------- */
        stage('1062224V-S2') {
            when { expression { return true } }   // Always valid for assignment
            steps {
                echo "1062224V-S2: Release Windows checked — Continue the pipeline"
            }
        }

        /* ----------------------------------------------------------
           Stage 3: Web Server Setup
        ----------------------------------------------------------- */
stage('1062224V-S3') {
    steps {
        sh '''
            echo "[1] Removing old container if exists..."
            docker rm -f 1062224V-web-server 2>/dev/null || true

            echo "[2] Starting fresh container..."
            docker run -d \
                --name 1062224V-web-server \
                -p 32700:80 \
                1062224v-temp-server-image

            echo "1062224V-S3: Apache is running on port 32700"
        '''
    }
}
        /* ----------------------------------------------------------
           Stage 4: Parallel Security Checks
        ----------------------------------------------------------- */
        stage('1062224V-parallel-S4') {
            parallel {

                stage('1062224V-S4A') {
                    steps {
                        echo "1062224V-S4A: SQL Injection (SQLi) Test — Report Generated"
                    }
                }

                stage('1062224V-S4B') {
                    steps {
                        echo "1062224V-S4B: Cross-Site Scripting (XSS) Test — Report Generated"
                    }
                }

            }
        }

        /* ----------------------------------------------------------
           Stage 5: User Approval
        ----------------------------------------------------------- */
        stage('1062224V-S5') {
            steps {
                script {
                    def choice = input(
                        id: 'ProceedOrAbort',
                        message: "1062224V — Continue the pipeline after reviewing security reports?",
                        parameters: [
                            choice(name: 'Action', choices: ['Proceed', 'Abort'])
                        ]
                    )

                    if (choice == 'Proceed') {
                        echo "1062224V-S5: Approved — Continuing to next stage"
                        env.CONTINUE_PIPELINE = 'true'
                    } else {
                        error("Pipeline aborted by user")
                    }
                }
            }
        }

        /* ----------------------------------------------------------
           Stage 6: Next Phase Preparation
        ----------------------------------------------------------- */
        stage('1062224V-S6') {
            when { expression { return env.CONTINUE_PIPELINE == 'true' } }
            steps {
                echo "1062224V-S6: Preparing for next phase..."
            }
        }

    }
}
