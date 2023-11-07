

`./bash/run_script_on_remote.sh {SSH_CONNECTION} {SCRIPT_PATH} '{SCRIPT_ARGS}'`

### Example
`./bash/run_script_on_remote.sh test_env ./bash/copy_folder_inside_docker.sh 'app_container:/var/data /home/user/data'`