As an external contributor you cannot upload files directly. Instead, you need to create a fork and submit your files via a pull request. This will also trigger our validation scripts to check the data format.

Here we guide you through the process of submitting forecasts using the github website (if you are familiar with github you may prefer to submit by using git in the command line, see [here]()). We assume that you already have your forecasts in the [required submission format](https://github.com/KITmetricslab/covid19-forecast-hub-de/wiki/Submission-Format).

_If you are already familiar with GitHub, our short version in [Pull Request Protocols](https://github.com/KITmetricslab/covid19-forecast-hub-de/wiki/Pull-Request-Protocols) is probably sufficient._

If you've already commited your submission folder and want to add a new forecast, please see [Subsequent Submissions](#Subsequent-Submissions).

# Fork the repository
1. Go to https://github.com/KITmetricslab/covid19-forecast-hub-de and click on `Fork` in the top right corner:
![fork](https://user-images.githubusercontent.com/25206417/82995308-b7f73900-a003-11ea-9be6-0143d632f72e.JPG)

This will create your personal copy of the repository. You can always come back to your fork by clicking on the `Fork` button. 

# Commit first submission to your fork

2. In your fork navigate to the folder `data-processed/`. This is where all forecasts are stored.
3. Click on "Upload files"
![upload1](https://user-images.githubusercontent.com/25206417/82996637-8bdcb780-a005-11ea-98c2-55a1e1f96497.JPG)

4. Drag and drop your submission folder:
![upload2](https://user-images.githubusercontent.com/25206417/82996811-cd6d6280-a005-11ea-8158-78421909dccf.JPG)
 _This may look like the files are uploaded seperately, but it will actually create the folder._

5. Select `commit directly to the master branch` and click on `Commit changes` (Note: this will commit to your fork).
![upload3](https://user-images.githubusercontent.com/25206417/82997254-6dc38700-a006-11ea-9cb1-9c1c8ad55fc4.JPG)

# Create pull request
6. Now that your submission is uploaded to your fork, the next step is to open a pull request to _pull_ your submission to the main repository. In your fork click on `New pull request`:
![pr](https://user-images.githubusercontent.com/25206417/82997754-17a31380-a007-11ea-8feb-0ecbe06ef2a6.JPG)

7. Make sure the `base repository` is the main repository (KITmetricslab) and the `head repository` is your fork (_instead of dwolffram it should be your username_) and then click on `Create pull request`
![pr2](https://user-images.githubusercontent.com/25206417/82998238-c47d9080-a007-11ea-9e1b-69f6c58647f7.JPG)

8. Enter a title (for example your model name and forecast date) and click on `Create pull request`.
![pr3](https://user-images.githubusercontent.com/25206417/82998836-7d43cf80-a008-11ea-8c56-ac6cfe7fd108.JPG)

# Wait for validation and merge (by admins)
That's it - now our validation scripts will check the data format, this may take a while. 
![travis](https://user-images.githubusercontent.com/25206417/82999597-897c5c80-a009-11ea-8e45-871699c7bd06.JPG)

When it has completed successfully, your submission will be merged to the main repository by one of our admins, with the additional manual check that the `forecast_date` is either the date the pull request was submitted or the previous date. Any exceptions to this rule should be justified and documented with a comment on the pull request.

You can also find your pull request [here](https://github.com/KITmetricslab/covid19-forecast-hub-de/pulls). If you run into any problems, please refer to our [troubleshooting](https://github.com/KITmetricslab/covid19-forecast-hub-de/wiki/Troubleshooting-Pull-Requests) or get in touch!


## Subsequent Submissions
If you've already created your submission folder and want to add a new forecast, do the following:

2b. In your fork navigate to your submission folder, for example `data-processed/ABC-exampleModel1`.

3b. Click on "Upload files".

4b. Drag and drop your newest forecast file.

Afterwards continue from step 5 until the end.