pipeline {
    agent any
    environment {
        DOTNET_CLI_HOME="C:\\Program Files\\dotnet"
    }
    stages {
        stage("Checkout") {
         steps {
               checkout scm
         }
        }
        stage("Restore") {
            steps {
                bat "dotnet restore"
            }
        }
        stage("Build") {
            steps {
                bat "dotnet build --configuration Release"
            }
        }
        stage("Test") {
            steps {
                bat "dotnet test --no-restore --configuration Release"
            }

        }
        stage("Publish") {
            steps {
                script {
                    bat "dotnet publish --no-restore --configuration Release --output .\\publish"
                }
            }
        }

    }
    post {
        success {
            echo "Build, TEst and Publish stages completed successfully."
        }
    }
stage("Publish") {
            steps {
                // Example :Copy files to deployment server
                bat 'xcpoy /E /Y publish\\* c:\\inetpub\\wwwroot\\firstdotnetproject\\'
}

