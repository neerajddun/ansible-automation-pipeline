pipeline {

    agent any 

    stages {

        stage('Checkout') {

            steps {

            checkout scm

            }
        }

        stage ('Ansible Execution') {

            steps {
                             
            ansiblePlaybook colorized: true, credentialsId: 'private-key',
             disableHostKeyChecking: true, 
             installation: 'ansible', 
             inventory: 'dev.inv', 
             playbook: 'file.yaml', 
             become: 'true',
             Colorized: 'true'
            }
        }

    }
}