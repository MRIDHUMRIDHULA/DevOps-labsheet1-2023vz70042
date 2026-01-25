pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'ls -l'
            }
        }
        stage('Test') {
            steps {
                echo 'Running Unit Tests'
                sh 'python3 -m pip install pytest'
                sh 'python3 -m pytest test_calculator.py'
            }
        }
        stage('Package') {
            steps {
                echo 'Packaging'
                sh 'python3 -m pip install wheel setuptools'
                sh 'python3 setup.py bdist_wheel'
                sh 'ls -l dist/'
            }
        }
    }
}