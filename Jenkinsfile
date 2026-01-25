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
                echo 'Setting up Virtual Environment and Running Tests'
                sh 'python3 -m venv venv'
                sh './venv/bin/pip install pytest'
                sh './venv/bin/pytest test_calculator.py'
            }
        }
        stage('Package') {
            steps {
                echo 'Packaging'
                sh './venv/bin/pip install wheel setuptools'
                sh './venv/bin/python setup.py bdist_wheel'
                sh 'ls -l dist/'
            }
        }
    }
}