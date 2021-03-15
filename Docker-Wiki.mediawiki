1.	Open terminal in “docker” folder of the code-execution service and execute the following command

        docker build –no-cache -t image-name –build-arg user_name=github-repo-user –build-arg repo_name=github-parent-repo-name

        When that command gets executed the parent repository will be cloned in the parent-build image and it will generate the parent jar that it will 
        be used for testing a user submission in order to verify the correctness of his solution. That image will be used as a base by other image that 
        will copy the generated jar and dependencies in its work directory and will copy a shell script named run.sh located in the “docker” folder, that 
        will be used for the remaining operations related to user solution testing. Finally, as the image entry point the shell script will be set as  an 
        executable and the number of needed parameters that need to be passed to the shell script through the docker run command will also be set.

2.	In the terminal execute the following command

        docker run -it image-name github-username github-password/token github-child-repo-username github-child-repo-name github-parent-repo-name

        When that command gets executed it will create a container based of the last image that was defined in the Dockerfile and it will pass the 
        entered parameters to the run.sh. The child repository will get cloned using the received from the console github user credentials, the child 
        repository owner and repository name. After that the child jar will be generated and it will be tested against the tests available in the parent 
        jar. 

3.	Sample output after running both commands

        After successful builds the image bellow shows what an output would look like if a user solution didn’t pass the tests
<img width="320" alt="Picture1" src="https://user-images.githubusercontent.com/53303687/111089469-b49e5100-8534-11eb-89e6-df94165bfb11.png">
