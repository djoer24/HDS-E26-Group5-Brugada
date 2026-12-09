# Model evaluation
Start Docker Desktop, then run these commands inside docker_project:

    docker build -t HDS-E26-Group5-Brugada .
    docker run --rm HDS-E26-Group5-brugada

Expected confusion matrix: [[25, 5], [27, 11]].
Rows = actual classes 0, 1; columns = predicted classes 0, 1.
Rebuild after changing project files. Only load model files you trust.
