## Welcome to the ICP_Assignment4 wiki!

>  Name : Venkata Bhavesh Reddy Polareddy

>  ClassId: 28

>  LabId : 7-1

> Mail-ID : vp5dt@mail.umkc.edu

>  Professor: YugYung Lee

GitHub Link: https://github.com/vp5dt/ICP_Assignment/tree/master/ICP_4

This Assignment is about creating android app that contains:-

1. Login Page that Takes Username and Password.

2. Translate page that takes Some text as input to Translate it to mentioned Language.


### Code Snippet for Taking Username and Password from User:
`<EditText
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:inputType="textEmailAddress"
        android:ems="10"
        android:id="@+id/txt_uname"
        android:hint="Username"
        android:layout_centerHorizontal="true"
        android:layout_marginTop="45dp" />
    <EditText
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:inputType="textPassword"
        android:ems="10"
        android:id="@+id/txt_Pwd"
        android:hint="Password"
        android:password="true"
        android:layout_below="@+id/txt_uname"
        android:layout_alignLeft="@+id/txt_uname"
        android:layout_alignStart="@+id/txt_uname"
        android:layout_marginTop="31dp" />`

### Code Snippet for validating Username and Password:
` public void checkCredentials(View v)
    {
        EditText usernameCtrl = (EditText)findViewById(R.id.txt_uname);
        EditText passwordCtrl = (EditText) findViewById(R.id.txt_Pwd);
        TextView errorText = (TextView)findViewById(R.id.lbl_Error);
        String userName = usernameCtrl.getText().toString();
        String password = passwordCtrl.getText().toString();
        boolean validationFlag = false;
        //Verify if the username and password are not empty.
        if(!userName.isEmpty() && !password.isEmpty()) {
            if(userName.equals("Team7") && password.equals("Team7")) {
                validationFlag = true;
            }
        }
        if(!validationFlag)
        {
            errorText.setVisibility(View.VISIBLE);
        }
        else
        {
            //This code redirects the from login page to the home page.
            Intent redirect = new Intent(LoginActivity.this, TranslateActivity.class);
            startActivity(redirect);
        }
    }
}
`

### Yandex Translate API:

`String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?" +
                "key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +
                "c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" +
                "lang=" + sourceLang +"-"+outputLang+"&[format=plain]&[options=1]&[callback=set]";`


## Screenshots:

### 1. Main Menu in Android App

![main menu](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP_4/documentation/menu.PNG)

### 2. Translate App Login Page

![main page](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP_4/documentation/mainpage.PNG)

### 3. Invalid Credentials

![invalidcredentials](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP_4/documentation/invalidcredentials.PNG)

### 4. Translate from English to Telugu 

![engtotelugu](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP_4/documentation/engtotelugu.PNG)

### 5. Translate from English to Spanish

![spanish](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP_4/documentation/engtospanish.PNG)


## References:- 

[1]. https://tech.yandex.com/translate/

[2]. https://phraseapp.com/blog/posts/android-how-to-translate-apps-in-android-studio/


Technical Partner GitHub Link: https://github.com/sunnyvineethreddy/ASE_ICP4

Technical Partner WIKI Link: https://github.com/sunnyvineethreddy/ASE_ICP4/wiki
 