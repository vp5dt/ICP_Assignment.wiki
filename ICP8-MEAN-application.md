## Welcome to the ICP_Assignment8 wiki!

>  Name : Venkata Bhavesh Reddy Polareddy

>  ClassId: 28

>  LabId : 7-1

> Mail-ID : vp5dt@mail.umkc.edu

>  Professor: YugYung Lee

GitHub Link: https://github.com/vp5dt/ICP_Assignment/tree/master/ICP8

## The things that cover in this ICP are:

1. Using nodeJS server to run our application on our web browser

2. Use on of our project related API to get JSON data from server side.

### Source Code in index.html pages:

` <div  ng-controller="View1Ctrl" style="top: 200px">
    <div class="menu" id="div_SearchContainer">
    <h1 align="absolute" style="text-align: center; color: #2a20b1">Enter ID of an issue</h1>
    <input type="text" id="txt_issueName" placeholder="Enter ISSUE ID" style="margin-left: 100px"/>
    <button id="btn_getDescription" ng-click="getDescription()">Get Description of that issue</button>
    </div>
    <div id="div_IssueDescription">
      <h2 style="text-align: center; color: #2a20b1"> Results</h2>
      <ul>
       <li ng-repeat="des in DescritpionList" style="font-size: x-large; color: #0e085e; text-align: center; list-style: none; list-style-position:inside;">
          <a  href="" ng-click="getDescription(des)" style="font-size: x-large; color: #5e5e5e; text-align: center;">{{des.name}}</a>
        </li>
      </ul>
    </div>`

In the above code we are using text input box to take values from the user and sending values to app.js and getting json data on the app.js. Here with the use of getDescription function we are getting description from the **API MedicAPI**

## Output Screenshot of Our Application:

![](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP8/Documentation/Capture4.PNG)

### Source code to extract data from API:

`   if (issueId != null &&  issueId != "") {
                document.getElementById('div_DescriptionList').style.display = 'none';
                //This is the API that gives the list of venues based on the place and search query.
                var handler = $http.get("https://sandbox-healthservice.priaid.ch/issues/"+issueId+"/info?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJlbWFpbCI6ImJoYXZlc2hyZWRkeTk5OUBnbWFpbC5jb20iLCJyb2xlIjoiVXNlciIsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL3NpZCI6IjI5MTAiLCJodHRwOi8vc2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL3ZlcnNpb24iOiIyMDAiLCJodHRwOi8vZXhhbXBsZS5vcmcvY2xhaW1zL2xpbWl0IjoiOTk5OTk5OTk5IiwiaHR0cDovL2V4YW1wbGUub3JnL2NsYWltcy9tZW1iZXJzaGlwIjoiUHJlbWl1bSIsImh0dHA6Ly9leGFtcGxlLm9yZy9jbGFpbXMvbGFuZ3VhZ2UiOiJlbi1nYiIsImh0dHA6Ly9zY2hlbWFzLm1pY3Jvc29mdC5jb20vd3MvMjAwOC8wNi9pZGVudGl0eS9jbGFpbXMvZXhwaXJhdGlvbiI6IjIwOTktMTItMzEiLCJodHRwOi8vZXhhbXBsZS5vcmcvY2xhaW1zL21lbWJlcnNoaXBzdGFydCI6IjIwMTgtMDItMjYiLCJpc3MiOiJodHRwczovL3NhbmRib3gtYXV0aHNlcnZpY2UucHJpYWlkLmNoIiwiYXVkIjoiaHR0cHM6Ly9oZWFsdGhzZXJ2aWNlLnByaWFpZC5jaCIsImV4cCI6MTUyMDYyNjc4MywibmJmIjoxNTIwNjE5NTgzfQ.FxtPiLdOEtlSgKrd1LLLArJ9SrcKAxinlQ3PWOfyUCM&language=en-gb&format=json");
                handler.success(function (data) {
                            $scope.desList[0] = {
                                "name": data.Description
                            };
`

Here in the APIMedic API We are passing issue id and getting description of the issue in the json file and printing on the user main screen on clicking the view Description function. We are using this API in out project to extract the disease based on the symptoms on the user entered symptoms.  



