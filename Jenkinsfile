pipeline {
    agent any

    environment {
        STAGING_SERVER = 'AWS EC2 staging instance'
        PRODUCTION_SERVER = 'AWS EC2 production instance'
    }

    stages {
        stage('Build') {
            steps {
                echo "Task: Install dependencies, then compile and package the code into a deployable artefact"
                echo "Tool: npm (npm ci, npm run build). For a Java project, Maven would do the same job"
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo "Task: Run unit tests to check that each function works as expected"
                echo "Task: Run integration tests to check that the components of the application work together"
                echo "Tools: Jest for unit tests, Supertest for API integration tests"
            }
        }

        stage('Code Analysis') {
            steps {
                echo "Task: Analyse the code to check it meets industry standards (bugs, code smells, duplication, coverage)"
                echo "Tools: SonarCloud (SonarQube) for quality analysis, ESLint for JavaScript style and linting rules"
            }
        }

        stage('Security Scan') {
            steps {
                echo "Task: Scan the code and its dependencies for known vulnerabilities (CVEs) and insecure code"
                echo "Tools: npm audit for dependency vulnerabilities, Snyk for dependency and code scanning"
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo "Task: Deploy the application to a staging server: ${env.STAGING_SERVER}"
                echo "Tool: AWS CodeDeploy"
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo "Task: Run integration tests on ${env.STAGING_SERVER} to check the application works in a production-like environment"
                echo "Tools: Postman collections run with Newman for API tests, Cypress for end-to-end tests"
            }
        }

        stage('Deploy to Production') {
            steps {
                echo "Task: Deploy the application to the production server: ${env.PRODUCTION_SERVER}"
                echo "Tool: AWS CodeDeploy"
            }
        }
    }
}
