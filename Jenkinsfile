@Library('shared-library') _

pipeline {
    agent any

    stages {
        stage('Initial') {
            steps {
                script {
                    echo "Detected branch: ${env.BRANCH_NAME}"

                    if (env.BRANCH_NAME.startsWith("feature/")) {
                        RUN_MODE = "feature"
                    } else if (env.BRANCH_NAME == "main") {
                        RUN_MODE = "main"
                    } else {
                        RUN_MODE = "other"
                    }
                    
                    echo "RUN_MODE = ${RUN_MODE}"
                }
            }
        }

        stage('Build') {
            steps {
                script {
                    if (RUN_MODE == "feature") {
                        echo "Feature branch detected. Running feature build steps..."
                        build()  
                    } 
                    else if (RUN_MODE == "main") {
                        echo "Main branch detected. Running main build steps..."
                        build()
                    } 
                    else {
                        echo "No build steps for this branch."
                    }
                }
            }
        }

        stage('Echo') {
            steps {
                script {
                    if (RUN_MODE == "feature" || RUN_MODE == "main") {
                        echo "Executing shared library echo function..."
                        echoing() 
                    }   
                    else {
                        echo "No echo steps for this branch."
                    }
                }
            }
        }
    }
}
