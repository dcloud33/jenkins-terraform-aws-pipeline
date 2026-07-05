pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        TF_DIR = 'terraform'
    }

    stages {
        stage('Set AWS Credentials') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'jenkins_test001'
                ]]) {
                    sh '''
                        echo "Checking AWS identity..."
                        aws sts get-caller-identity
                    '''
                }
            }
        }

        stage('Check Workspace') {
            steps {
                sh '''
                    echo "Current directory:"
                    pwd

                    echo "Files in repo root:"
                    ls -la

                    echo "Terraform files found:"
                    find . -name "*.tf"
                '''
            }
        }

        stage('Initialize Terraform') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'jenkins_test001'
                ]]) {
                    sh '''
                        terraform -chdir=$TF_DIR init
                    '''
                }
            }
        }

        stage('Validate Terraform') {
            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    sh '''
                        echo "Running terraform validate..."
                        terraform -chdir=$TF_DIR validate
                        echo "Terraform validate completed."
                    '''
                }
            }
        }

        stage('Plan Terraform') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'jenkins_test001'
                ]]) {
                    sh '''
                        terraform -chdir=$TF_DIR plan -out=tfplan
                    '''
                }
            }
        }

        stage('Apply Terraform') {
            steps {
                input message: 'Approve Terraform Apply?', ok: 'Deploy'

                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'jenkins_test001'
                ]]) {
                    sh '''
                        terraform -chdir=$TF_DIR apply tfplan
                    '''
                }
            }
        }

        stage('Optional Destroy') {
            steps {
                script {
                    def destroyChoice = input(
                        message: 'Do you want to run terraform destroy?',
                        ok: 'Submit',
                        parameters: [
                            choice(
                                name: 'DESTROY',
                                choices: ['no', 'yes'],
                                description: 'Select yes to destroy resources'
                            )
                        ]
                    )

                    if (destroyChoice == 'yes') {
                        withCredentials([[
                            $class: 'AmazonWebServicesCredentialsBinding',
                            credentialsId: 'jenkins_test001'
                        ]]) {
                            sh '''
                                terraform -chdir=$TF_DIR destroy -auto-approve
                            '''
                        }
                    } else {
                        echo 'Skipping destroy'
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Terraform deployment completed successfully!'
        }
        failure {
            echo 'Terraform deployment failed!'
        }
    }
}
