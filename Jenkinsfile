// Declarative Pipeline Script
pipeline {
    // 1. Specify Agent
    // Tells Jenkins where to run the pipeline. 'any' means any available agent.
    agent any

    // 2. Define Stages
    // The 'stages' block contains all the work for this pipeline.
    stages {
        // 3. Define the "Build" Stage
        stage('Build') {
            steps {
                // Steps for the build stage
                echo 'Building the application...'
                // In a real project, this might be: sh 'mvn clean install'
            }
        }

        // 4. Define the "Test" Stage
        stage('Test') {
            steps {
                // Steps for the test stage
                echo 'Running automated tests...'
                // In a real project, this might be: sh 'mvn test'
            }
        }

        // 5. Define the "Deploy" Stage
        stage('Deploy') {
            steps {
                // Steps for the deploy stage
                echo 'Deploying the application...'
                // In a real project, this might be: sh './deploy.sh'
            }
        }
    }

    // 6. Post-build Actions
    // The 'post' section defines actions that run at the end of the pipeline's execution.
    post {
        always {
            echo 'Pipeline execution finished.'
        }
        success {
            echo 'The pipeline was successful!'
        }
        failure {
            echo 'The pipeline failed. Please check the logs.'
        }
    }
}
