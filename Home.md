Welcome to the batch-jobs wiki!

## Build with parameter pipeline job1

Input Parameteres

RELEASE_BRANCH_NAME=releasev1
GITHUB_SOURCE_URL=https://github.com/hemanth22/batch-jobs.git
SOURCE_BRANCH_NAME=master

`
@Library('master-shared-pipeline-studio') _

pipeline {
    agent any

    environment {
        VAULT_ADDR = "http://0.0.0.0:8200"
        VAULT_USERNAME = "hemanth"
        VAULT_PASSWORD="hemanthbitra"
        SOURCE_BRANCH_NAME = "${params.SOURCE_BRANCH_NAME}"
        RELEASE_BRANCH_NAME = "${params.RELEASE_BRANCH_NAME}"
        GITHUB_SOURCE_URL = "${params.GITHUB_SOURCE_URL}"
        ANSIBLE_PLAYBOOK = 'deploy.playbook'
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
                    //CYBERARK_OBJECT_ID = parseDeployJsonAndSetEnvVars("${WORKSPACE}/deploy.json")
                    def cyberarkObjectId = parseDeployJsonAndSetEnvVars("${WORKSPACE}/deploy.json")
                    env.CYBERARK_OBJECT_ID = cyberarkObjectId
                    echo "Parsed and set environment variable: ${env.CYBERARK_OBJECT_ID}"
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
`
