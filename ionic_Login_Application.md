## Welcome to the ICP_Assignment6 wiki!

>  Name : Venkata Bhavesh Reddy Polareddy

>  ClassId: 28

>  LabId : 7-1

> Mail-ID : vp5dt@mail.umkc.edu

>  Professor: YugYung Lee

### GitHub Link: https://github.com/vp5dt/ICP_Assignment/tree/master/ICP6

This Application is about deploying web application in both Android and Ios Devices Using IONIC. The main Advantage of the IONIC is we can write code for web the same code can be used for Android and ios application. It make developers work easy by making code **Write once and use anywhere.**

## Source Code for Login page:-

`<body ng-app="todo" ng-controller="TodoCtrl">
  <ion-side-menus>
    <!-- Center content -->
    <ion-side-menu-content>
      <ion-header-bar class="bar-dark">
        <h1 class="title">Login</h1>
        <button class="button button-icon" ng-click="newTask()">Register</button>
         </button>
      </ion-header-bar>
      <ion-content>
          <div align="center">
           username<input type="text" name="username" id="username" placeholder="Enter Username">
			 password<input type="password" name="password" placeholder="Enter Password">
			 <button onclick="welcomeFunction()"> Login </button>
          </div>
    <script>
function welcomeFunction()
{
var x = document.getElementById("username").value;
console.log(x);
alert("welcome "+x);
}
</script>
      </ion-content>
    </ion-side-menu-content>`

## Source Code for Register Page:-

`<ion-content>
  Username <input type="text" name="name" placeholder="enter UserName">
	First name <input type="text" name="firstName" placeholder="enter FirstName">
	Lastname <input type="text" name="lastName" placeholder="enter LasName">
	Password <input type="password" name="password" placeholder="Enter Password">
	Confirm password <input type="password" name="password" placeholder="Re-enter Password">
    <a href="http://localhost:8100/index.html"><input type="button" value="Register"></a>
   </ion-content>`

## Screenshot of login page:-

![login](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP6/Documentation/login.png)

## Screenshot of logging as User:-

![bhaveshlogin](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP6/Documentation/bhaveshlogin.png)

## Screenshot of Register Page:- 

![register](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP6/Documentation/bhaveshregister.png)


# References:-

[1]. https://ionicframework.com/docs/

Technical Partner Github Link:-https://github.com/sunnyvineethreddy/ASE_ICP-S/tree/master/ICP6

Techincal Partner Wiki Link:-https://github.com/sunnyvineethreddy/ASE_ICP-S/wiki