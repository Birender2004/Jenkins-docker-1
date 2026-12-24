pipeline{
agent any

stages{
stage("Build"){
steps{
sh 'docker build -t demo-app .'
}

}

stage("Execute"){
steps{
sh 'docker rm -f dummy-app || true'
sh 'docker run -d -p 5000:5000 --name dummy-app demo-app'
}
}



}

}
