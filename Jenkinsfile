pipeline {
	agent any

	options {
		timestamps()
		ansiColor('xterm')
		buildDiscarder(logRotator(numToKeepStr: '10'))
	}

	environment {
		DOCKER_REGISTRY = 'docker.io'
		DOCKER_REPO = '' // set to e.g. "myuser/myrepo"
		SONAR_HOST_URL = '' // set SonarQube URL
		SONAR_PROJECT_KEY = '' // set Sonar project key
		SONAR_TOKEN = '' // set token or configure credentials in Jenkins
	}

	stages {
		stage('Pull main') {
			steps {
				script {
                    sh 'git fetch --all --prune'
                    sh 'git checkout main || git checkout -b main origin/main'
                    sh 'git reset --hard origin/main'
                    sh 'git pull origin main'
				}
			}
		}

        stage('Echo Environment Variables') {
            steps {
                script {
                    echo "DOCKER_REGISTRY: ${env.DOCKER_REGISTRY}"
                    echo "DOCKER_REPO: ${env.DOCKER_REPO}"
                    echo "SONAR_HOST_URL: ${env.SONAR_HOST_URL}"
                    echo "SONAR_PROJECT_KEY: ${env.SONAR_PROJECT_KEY}"
                    echo "SONAR_TOKEN: ${env.SONAR_TOKEN ? '****' : 'Not Set'}"
                }
            }
        }

		// stage('Style Check') {
		// 	steps {
		// 		script {
        //             sh '''
        //             python -m pip install --upgrade pip
        //             pip install black flake8
        //             black --check .
        //             flake8 .
        //             '''
		// 		}
		// 	}
		// }

		// stage('SonarQube Scan') {
		// 	when {
		// 		expression { return env.SONAR_TOKEN?.trim() }
		// 	}
		// 	steps {
		// 		script {
		// 			def sonarCmd = "sonar-scanner -Dsonar.projectKey=${env.SONAR_PROJECT_KEY} -Dsonar.host.url=${env.SONAR_HOST_URL} -Dsonar.login=${env.SONAR_TOKEN}"
        //             sh sonarCmd
		// 		}
		// 	}
		// }

		// stage('Build & Push Docker') {
		// 	steps {
		// 		script {
		// 			def imageTag = "${env.DOCKER_REGISTRY}/${env.DOCKER_REPO}:${env.BUILD_NUMBER}"

		// 			// Use Jenkins credential id 'docker-hub' (username/password) or set DOCKER_USER/DOCKER_PASS env vars
		// 			if (binding.hasVariable('DOCKER_USER') && binding.hasVariable('DOCKER_PASS')) {
        //                 sh "docker login ${env.DOCKER_REGISTRY} -u ${env.DOCKER_USER} -p ${env.DOCKER_PASS}"
        //                 sh "docker build -t ${imageTag} ."
        //                 sh "docker push ${imageTag}"
		// 			} else {
		// 				withCredentials([usernamePassword(credentialsId: 'docker-hub', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
        //                     sh "docker login ${env.DOCKER_REGISTRY} -u ${DOCKER_USER} -p ${DOCKER_PASS}"
        //                     sh "docker build -t ${imageTag} ."
        //                     sh "docker push ${imageTag}"
		// 				}
		// 			}
		// 		}
		// 	}
		// }
	}

	post {
		always {
			cleanWs()
		}
		success {
			echo 'Pipeline completed successfully.'
		}
		failure {
			echo 'Pipeline failed. Check console output.'
		}
	}
}


