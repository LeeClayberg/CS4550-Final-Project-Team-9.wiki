*My API does not seem to be working when I try to deploy it on Heroku but it does work locally. I am still in the process of trying to figure this out but searching and listing details works as shown in the screenshots below.*

# Prototype
## API
The API that is being used is Comic Vine. The Comic Vine API holds more than 500,000 comic book issues that date back to the late 1930's. The API allows for multiple different ways to search the content whether it be by volume, issue or characters. Each individual issue holds a lot of information including characters, dates, issue number, volume, and a description.
## Search Criteria & Results
For this prototype, the user is able to use the search bar in the header to search for issues in the database matching the given string once the search button is pressed. All issues pertaining to search string will appear in a results box below. Each page of results contains 12 issues but the user can easily page through the results with the buttons located on the bottom. The results always allows the user easy access to the first and last page of results. By clicking on an issue, the user will be directed to the details page.
## Details Page
Every issue has its unique details page. At the top of the details page the issue's cover image is shown along with the issue name, volume, number, cover date, and store date along with a list of the characters that appear in the issue(this list is truncated so to see the full list, hover over character box). Below the basic information is a description about the issue and a list of related comics. The user can navigate to any of the related comic issues by clicking on them. To the left of the details page is the (currently static) review column. This will eventually include reviews by the users pertaining to the issue.
## Example Queries
### Search 'superman'
![](https://raw.githubusercontent.com/LeeClayberg/cs4550-20sum1-team09-final-project/master/SupermanResults.png)
### Search 'superman', Click on first result 'Superman ft. Super Sons'
![](https://raw.githubusercontent.com/LeeClayberg/cs4550-20sum1-team09-final-project/master/DetailsTop.png)
![](https://raw.githubusercontent.com/LeeClayberg/cs4550-20sum1-team09-final-project/master/DetailsBottom.png)
### Search 'superman', Click on first result 'Superman ft. Super Sons', Click on first related issue
![](https://raw.githubusercontent.com/LeeClayberg/cs4550-20sum1-team09-final-project/master/RelatedIssue.png)
