pipeline {
    agent any

    parameters {
        string(name: 'JIRA_ID', defaultValue: '', description: 'JIRA ticket ID')
        choice(name: 'GIT_REPOSITORY', choices: ['coffee-shop'])
        choice(name: 'TARGET_SERVER', choices: ['local-simulation'])
        text(name: 'FILES_TO_DEPLOY',
             defaultValue: 'inventory_service/service.py',
             description: 'Files to deploy, one per line')
    }

    environment {
        DEPLOYMENT_HOME = '/Users/ughangare/File-Deployment-Project'
    }

    stages {
        stage('Deploy Files') {
            steps {
                sh '''
                    set -eu

                    if [ -z "$JIRA_ID" ]; then
                        echo "ERROR: JIRA ID is required."
                        exit 1
                    fi

                    if [ -z "$(printf '%s' "$FILES_TO_DEPLOY" | tr -d '[:space:]')" ]; then
                        echo "ERROR: At least one file is required."
                        exit 1
                    fi

                    echo "JIRA Ticket: $JIRA_ID"
                    echo "Repository: $GIT_REPOSITORY"
                    echo "Target: $TARGET_SERVER"

                    printf '%s\\n' "$FILES_TO_DEPLOY" > deploy-files.txt

                    docker run --rm \
                        --volumes-from jenkins \
                        -v "$DEPLOYMENT_HOME:/deployment" \
                        -e WORKSPACE="$WORKSPACE" \
                        alpine:3.20 \
                        sh "$WORKSPACE/deploy.sh"
                '''
            }
        }
    }
}
