node {
    stage('Clone') {
        git branch: 'main', credentialsId: 'github-token', url: 'https://github.com/theoxnt/decouverte_jenkins.git'
    }
    stage('Build') {
        powershell '''javac HelloWorld.java'''
    }
    stage('Run') {
        powershell '''java HelloWorld'''
    }
}