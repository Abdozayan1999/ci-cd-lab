pipeline {

	agent any
	stages {
	
	stage('checkout') {
	steps{
		echo 'Getting source coe...'
		}
	}
	
	stage('build'){
	
	steps{

		echo 'Building Application..'
	}
	
	}
	stage('test'){
	
	steps{

		sh 'pytest'
		}
	}
	
	stage('Package')
	{
	steps{
		 sh 'tar -czf ci-cd-lab.tar.gz app.py test_app.py'
		}
}
}

post {
 success{
	            echo 'Pipeline completed successfully!'
}
failure{
echo 'Pipeline failed!'
}
}
}
