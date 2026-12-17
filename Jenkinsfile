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
                             
            ansiblePlaybook credentialsId: 'private-key',
                                disableHostKeyChecking: true,
                                installation: 'Ansible',
                                inventory: 'dev.inv',
                                playbook: 'file.yaml',
                                become: true,
                                colorized: true
            }
        }
    }


}