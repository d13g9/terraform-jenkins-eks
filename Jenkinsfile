
pipeline {
    agent any

    environment {
         AWS_ACCESS_KEY_ID = credentials('AWS_ACCESS_KEY_ID')
        AWS_SECRET_ACCESS_KEY = credentials('AWS_SECRET_ACCESS_KEY')
        AWS_REGION = 'us-east-1'
    }

    stages {
        stage('Clone Repository') {
            steps {
                git(url:'https://github.com/Dynatrace/easytrade.git', branch:'main')
            }
        }
        

        stage('Terraform Init') {
            steps {
                dir('C:\\Users\\diego.rosa\\OneDrive - Dynatrace\\Documents\\my_devops_project'){
                    bat  "cd"
                    bat 'terraform init'
                } 
                
            }
        }

        stage('Terraform Apply') {
            steps {
                 dir('C:\\Users\\diego.rosa\\OneDrive - Dynatrace\\Documents\\my_devops_project'){
                    bat "cd"
                    bat 'terraform apply -auto-approve'
                 }
            }
        }

        stage('Configure kubectl') {
            steps {
                bat 'aws eks update-kubeconfig --region us-east-1 --name easytrade-cluster'
            }
        }

        stage('Deploy to EKS') {
            steps {
                bat 'kubectl apply -f kubernetes-manifests/base/'
            }
        }
    }
}
