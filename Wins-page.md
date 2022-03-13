# Wins page

## Current process for wins to appear on the wins page
* User fills out form
  * Form answer goes onto a spreadsheet automatically
    * A formula reformats a copy of the answer into another sheet in the spreadsheet for review
  * A GitHub Action uses Google App Script to create an issue on the project board notifying us that the new submission needs to be reviewed
![image](https://user-images.githubusercontent.com/37763229/158071517-0e074b14-11b1-4aa4-bb7a-d129d68cb6f1.png)
    * Submission is reviewed by product (in the spreadsheet)
      * If acceptable, mark true for show on website
      * If exceptional, mark true for showing on about page
      * If not acceptable, mark false for show on website

