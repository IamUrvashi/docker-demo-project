pipeline {
    agent any

    parameters {
        string(
            name: 'JIRA_ID',
            defaultValue: '',
            description: 'Approved JIRA ticket ID'
        )

        choice(
            name: 'GIT_REPOSITORY',
            choices: ['coffee-shop'],
            description: 'Source repository'
        )

        choice(
            name: 'TARGET_SERVER',
            choices: ['local-simulation', 'ec2'],
            description: 'Select deployment target'
        )

        text(
            name: 'FILES_TO_DEPLOY',
            defaultValue: 'inventory_service/service.py',
            description: 'Files to deploy, one per line'
        )
    }

    environment {
        DEPLOYMENT_HOME = '/Users/ughangare/File-Deployment-Project'
    }

    stages {
        stage('Validate and Prepare') {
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

                    printf '%s\\n' "$FILES_TO_DEPLOY" > deploy-files.txt

                    echo "JIRA Ticket: $JIRA_ID"
                    echo "Repository: $GIT_REPOSITORY"
                    echo "Target: $TARGET_SERVER"
                    echo "Files to deploy:"
                    cat deploy-files.txt
                '''
            }
        }

        stage('Local Deployment') {
            when {
                expression { params.TARGET_SERVER == 'local-simulation' }
            }
            steps {
                sh '''
                    set -eu

                    docker run --rm \
                        --volumes-from jenkins \
                        -v "$DEPLOYMENT_HOME:/deployment" \
                        -e WORKSPACE="$WORKSPACE" \
                        alpine:3.20 \
                        sh "$WORKSPACE/deploy.sh"
                '''
            }
        }

        stage('EC2 Deployment') {
            when {
                expression { params.TARGET_SERVER == 'ec2' }
            }
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ec2-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    ),
                    string(
                        credentialsId: 'ec2-host',
                        variable: 'EC2_HOST'
                    )
                ]) {
                    sh '''
                        set -eu

                        SSH_OPTIONS="-i $SSH_KEY -o StrictHostKeyChecking=yes -o UserKnownHostsFile=/var/jenkins_home/.ssh/known_hosts"

                        REMOTE_BASE="/home/ec2-user/File-Deployment-Project"
                        REMOTE_STAGE="$REMOTE_BASE/staging/build-$BUILD_NUMBER"
                        REMOTE_DEPLOY="$REMOTE_BASE/deployment-target"
                        REMOTE_BACKUP="$REMOTE_BASE/backups"

                        BUNDLE_DIR="$WORKSPACE/ec2-bundle"

                        rm -rf "$BUNDLE_DIR"
                        mkdir -p "$BUNDLE_DIR"

                        while IFS= read -r FILE_PATH || [ -n "$FILE_PATH" ]; do
                            [ -z "$FILE_PATH" ] && continue

                            case "$FILE_PATH" in
                                /*|..|../*|*/../*|*/..|*\\*)
                                    echo "ERROR: Invalid file path: $FILE_PATH"
                                    exit 1
                                    ;;
                            esac

                            if [ ! -f "$WORKSPACE/$FILE_PATH" ]; then
                                echo "ERROR: Source file does not exist: $FILE_PATH"
                                exit 1
                            fi

                            mkdir -p "$BUNDLE_DIR/$(dirname "$FILE_PATH")"
                            cp "$WORKSPACE/$FILE_PATH" "$BUNDLE_DIR/$FILE_PATH"

                        done < "$WORKSPACE/deploy-files.txt"

                        cp "$WORKSPACE/deploy.sh" "$BUNDLE_DIR/deploy.sh"
                        cp "$WORKSPACE/deploy-files.txt" "$BUNDLE_DIR/deploy-files.txt"

                        tar -czf "$WORKSPACE/ec2-deployment.tar.gz" \
                            -C "$BUNDLE_DIR" .

                        ssh $SSH_OPTIONS "$SSH_USER@$EC2_HOST" \
                            "mkdir -p '$REMOTE_STAGE'"

                        scp $SSH_OPTIONS \
                            "$WORKSPACE/ec2-deployment.tar.gz" \
                            "$SSH_USER@$EC2_HOST:$REMOTE_STAGE/"

                        ssh $SSH_OPTIONS "$SSH_USER@$EC2_HOST" \
                            "EC2_STAGE='$REMOTE_STAGE' DEPLOY_ROOT='$REMOTE_DEPLOY' BACKUP_ROOT='$REMOTE_BACKUP' sh -s" <<'REMOTE_SCRIPT'
                        set -eu

                        cd "$EC2_STAGE"

                        tar -xzf ec2-deployment.tar.gz

                        # Initialize target files that do not exist yet.
                        while IFS= read -r FILE_PATH || [ -n "$FILE_PATH" ]; do
                            [ -z "$FILE_PATH" ] && continue

                            TARGET="$DEPLOY_ROOT/$FILE_PATH"

                            if [ ! -f "$TARGET" ]; then
                                mkdir -p "$(dirname "$TARGET")"
                                cp "$EC2_STAGE/$FILE_PATH" "$TARGET"
                                echo "Initialized new target: $TARGET"
                            fi
                        done < "$EC2_STAGE/deploy-files.txt"

                        # Run the existing deployment and verification script.
                        WORKSPACE="$EC2_STAGE" \
                        DEPLOY_ROOT="$DEPLOY_ROOT" \
                        BACKUP_ROOT="$BACKUP_ROOT" \
                        sh "$EC2_STAGE/deploy.sh"

                        echo "EC2 deployment process finished."
REMOTE_SCRIPT
                    '''
                }
            }
        }
    }
}
