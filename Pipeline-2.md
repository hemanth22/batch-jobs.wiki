## Pipeline 2

```
import groovy.json.JsonSlurper  // Import the JsonSlurper class

pipeline {
    agent any

    environment {
        SOURCE_BRANCH_NAME = "${params.SOURCE_BRANCH_NAME}"
        RELEASE_BRANCH_NAME = "${params.RELEASE_BRANCH_NAME}"
        GITHUB_SOURCE_URL = "${params.GITHUB_SOURCE_URL}"
    }

    stages {
        stage("Initialization of Jenkins") {
            steps {
                sh '''
                echo "Initial step"
                ls
                ls $WORKSPACE/
                '''
                echo "${GITHUB_SOURCE_URL}"
                echo "${RELEASE_BRANCH_NAME}"
            }
        }
        
        stage('Checkout SCM') {
            steps {
                script {
                    // Custom SCM configuration using GitSCM class with dynamic branch name
                    echo "Checking out the source code"
                    def scmConfig = [$class: 'GitSCM',
                        branches: [[name: "${RELEASE_BRANCH_NAME}"]],
                        doGenerateSubmoduleConfigurations: false,
                        userRemoteConfigs: [[
                            url: ""+GITHUB_SOURCE_URL+"",  // Replace with your Git repository URL
                            credentialsId: '16aac721-d9ed-49c5-94e3-8e573e1c5f8e'  // Replace with your credentials ID if necessary
                        ]]
                    ]
                    def scmData = checkout(scmConfig)

                    // Get the commit date of the last commit
                    GIT_COMMIT_DATE = sh(returnStdout: true, script: 'git log -1 --format=%cd --date=iso').trim()

                    // Extracting and echoing Git branch, commit, and URL
                    echo "scmData.GIT_BRANCH=${scmData.GIT_BRANCH}"
                    echo "scmData.GIT_COMMIT=${scmData.GIT_COMMIT}"
                    echo "scmData.GIT_URL=${scmData.GIT_URL}"
                    commitId=sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.version=env.BUILD_NUMBER+'_'+commitId
                    echo "Build Version: ${version}"
                    checkout([
                      $class: 'GitSCM',
                      branches: [[name: 'main']],  // Specify the branch to check out
                      extensions: [[$class: 'RelativeTargetDirectory', relativeTargetDir: 'pipeline']],  // Checkout into 'pipeline' directory
                      userRemoteConfigs: [[credentialsId: '16aac721-d9ed-49c5-94e3-8e573e1c5f8e',  // Jenkins credentials ID
                      url: "https://github.com/hemanth22/pipeline-studio.git" ]]
                    ])
                }
            }
        }
        
        stage('Parse Deploy JSON and Set Env Vars') {
            steps {
                script {
                    // Call the function defined outside the pipeline
                    CYBERARK_OBJECT_ID =parseDeployJsonAndSetEnvVars("${WORKSPACE}/deploy.json")
                }
            }
        }

        stage("Retrive secrets from vault") {
            steps {
                script {
                    // Login to Vault and retrieve secrets using the function
                    def secret = vaultLoginAndRetrieveSecret(env.VAULT_USERNAME, env.VAULT_PASSWORD, CYBERARK_OBJECT_ID)
                    echo "Retrieved secret: ${secret}"
                    // Set the retrieved secret as a global environment variable
                    env.SUDO_PASSWORD = secret
                    echo "Retrieved secret and set as GLOBAL_SECRET: ${env.SUDO_PASSWORD}"
                }
            }
        }
        
        stage('Archive') {
            steps {
                sh '''
                cd $WORKSPACE/
                zip -v -9 archive.zip healthcheck.sh checkspace.sh
                '''
            }
        }
        
        stage('Deploy') {
            steps {
                    echo "Object ID: ${CYBERARK_OBJECT_ID}"
                    echo "Deploying project. Last commit date: ${GIT_COMMIT_DATE}"
                    // Insert your deployment steps here
                    sh '''
                    ls $WORKSPACE/
                    echo "================================================="
                    ls $WORKSPACE/pipeline/BIT
                    echo "================================================="
                    cp -v $WORKSPACE/pipeline/BIT/deploy.playbook $WORKSPACE
                    echo "================================================="
                    ls $WORKSPACE/
                    echo "================================================="
                    '''
                    runAnsiblePlaybook(ANSIBLE_PLAYBOOK, env.SUDO_PASSWORD)
            }
        }
    }

    post {
        always {
            echo "Pipeline completed. Last commit date was: ${GIT_COMMIT_DATE}"

            // Clean up the workspace
            deleteDir()
        }
    }
}

def parseDeployJsonAndSetEnvVars(jsonFilePath) {
    def jsonFile = new File(jsonFilePath)
    def jsonSlurper = new JsonSlurper()
    def deployment = jsonSlurper.parse(jsonFile)
    
    def ipaddress = deployment.ipaddress
    def username = deployment.username
    def hostname = deployment.hostname
    
    def envVarName = "${ipaddress}-${username}-${hostname}".replaceAll("\\.", "_")
    def envVarValue = "${ipaddress}-${username}-${hostname}"
    
    // Set the environment variable
    env."${envVarName}" = envVarValue
    
    // Print to confirm
    println "Set environment variable: ${envVarName}=${envVarValue}"
    
    return envVarValue  // Return the environment variable value
}

// Define the function outside the pipeline
def runAnsiblePlaybook(playbook,password) {
    sh """
        ansible-playbook -vvvvv ${playbook} -e "ansible_become_pass=${password}"

    """
}

def vaultLoginAndRetrieveSecret(username, password, objectId) {
    // Define the Vault address and login command
    def vaultAddr = env.VAULT_ADDR
    def loginCommand = "vault login -method=userpass username=${username} password=${password}"
    
    // Execute the Vault login command
    sh(script: loginCommand, returnStatus: true) // returnStatus: true allows capture of exit status

    // Define the command to retrieve the secret
    def getSecretCommand = "vault kv get -field=password secret/PRD_VM_LINUX_APP/${objectId}"
    
    // Retrieve the secret and capture its value
    def secret = sh(script: getSecretCommand, returnStdout: true).trim()
    
    return secret
}
```