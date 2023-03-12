## STEP 1. Create a new conda environment
Open an anaconda prompt and create an environment -
```bash
conda create -n <your_env_name> python=3.7 -y
```
Activate the environment -
```bash
conda activate <your_env_name>
```

## STEP 2. Create a default structure
Install cookiecutter template
```bash
pip install cookiecutter
```
Start a new project
```bash
cookiecutter https://github.com/drivendata/cookiecutter-data-science
```

After above step you'll be given options in the command line.
1. project_name:
2. repo_name:
3. author_name:
4. description:
5. Select open_source_license:
6. s3_bucket [Optional]:
7. Select python_interpreter:

Once you are done with above step you'll see a following directory structure inside a directory by your given project_name


## STEP 3. Get the dataset
Clone it from the [Dataset Repository](https://github.com/iNeuron-Pvt-Ltd/wafer-dataset) or 
directly-
[Download Dataset](https://github.com/iNeuron-Pvt-Ltd/wafer-dataset/archive/main.zip)

Now extract the Prediction_Batch_files, Training_Batch_Files directory in the root directory of the project

## STEP 4. Initialize git in Current working directory in your terminal, command prompt or git bash.
```bash
git init
```
**Note**
If git is not installed in your system then download it from [GIT-SCM](https://git-scm.com/) site

## STEP 5. Install DVC and its gdrive extension
```bash
pip install dvc
pip install dvc[gdrive]
```

## STEP 6. Initialize DVC
```bash
dvc init
```

## STEP 7. Add data into dvc for tracking
```bash
dvc add data/raw/wafer-dataset-main/Training_Batch_Files/*.csv data/raw/wafer-dataset-main/Prediction_Batch_files/*.csv
```
**Note** dataset path change according to your path


## STEP 8. Do the first commit and push to the remote repository
run below commands on by one -

```bash
git add . && git commit -m "first commit and added raw data"

git branch -M main

git remote add origin https://github.com/<USERNAME>/<REPONAME>.git

git push -u origin main
```
**note** replace USERNAME , REPONAME with your information

## STEP 9. Create and checkout a development branch for our development
```bash
git checkout -b dev
```

## STEP 10. Add remote storage
```bash
dvc remote add -d storage gdrive://<DRIVE ID>

git add .dvc/config && git commit -m "Configure remote storage"
```
note create a google drive folder and replace the DRIVE_ID with the folder id

![image](https://user-images.githubusercontent.com/55790877/224533386-74249fa7-c507-4e1f-adf6-e82e676358d6.png)

## STEP 11. Push the data to the remote storage
```bash
dvc push
```

This step will ask you to authenticate yourself by clicking on the link which will appear in the terminal.
Once you allow dvc to read and write on gdrive it'll give an access token which you'll paste in the terminal.
Now the copy of your data will be pushed to the gdrive
Above step will create a gdrive credential file (Now check next step).

## STEP 12. Add Gdrive credential secrets in github repo secrets.
Find this credentials in the given path
```bash
.dvc >> temp >> gdrive-user-credentials.json
```
Now to add the secrets in your github repo -

* Go to settings
* secrets
* Click on add secrets
* Give name of secretes
* Paste the json file content from gdrive-user-credentials.json