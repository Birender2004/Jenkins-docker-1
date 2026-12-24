pipeline{
agent any

stages{
stage("Build"){
steps{
sh 'docker build -t demo-app .'
}

}

stage("Tag"){
steps{
sh 'docker tag demo-app birender2026/demo-app:v1'
}
  }

stage("Image Testing"){
steps{
sh 'docker rm -f dummy-app || true'
sh 'docker run -d -p 5000:5000 --name dummy-app demo-app'
echo "Image running successfully"
}
}

stage("Deploy"){
steps{
withCredentials([usernamePassword(
  credentialsId: "docker",
  usernameVariable: "user",
  passwordVariable: "pass")]){
  sh 'echo "$pass" | docker login -u "$user" --password-stdin'
  sh 'docker push birender2026/demo-app:v1'
}
  
  }



}

}
}
