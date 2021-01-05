## Example pipeline

```
node {
    stage('Preparation') { // for display purposes
       
    }
    stage('Build') {
        
    }
    stage('testing') {
        parallel Chrome: {
            stage ('Chrome'){
            }
        }, Firefox: {
            stage ('Firefox'){
            }
        }, IE: {
            stage ('IE'){
            }
        }
    }
    stage("Deploy"){}
}

```