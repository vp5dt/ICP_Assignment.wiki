## Welcome to the ICP_Assignment3 wiki!

>  Name : Venkata Bhavesh Reddy Polareddy

>  ClassId: 28

>  LabId : 7-1

> Mail-ID : vp5dt@mail.umkc.edu

>  Professor: YugYung Lee

This ICP is for creating a Web Interface that take product as input and shows calories and total weight of the product and gives us a play button to play the speech combination of item, calories and total weight. 

In this Assignment we are going to use **Edamam nutrition API** to get the nutrition details and **Watson Text-to-Speech API**  to give the voice of the text taken from Edamam API

### 1. Edamam API Code Snippet

`$http.get('https://api.edamam.com/api/nutrition-data?app_id=51b3b391&app_key=dbb68741e240bcff5bbdfa07bc731c59&ingr='+item).success(function(data)` 

The above code is helpful to get the nutrition information from the Item specified

### 2. Watson Text-To-Speech API code snippet 

`$scope.shownutrition = {
                    html: "calories: " + cal + "</br>weight:" + wei+"</br></br>" +
                    "<a href=\"https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=b234d9a3-d86a-4476-9c56-07173e317489&password=0pmyS3pDPqUv&text="+voice+"\"><img src='img/download.png' width=\"70\" height=\"75\" > </a>"
                }`

# Screenshots of the OUTPUT: 

## 1. Web Interface for showing Nutritrion

![interface](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP3/documentation/webinterface.png)

## 2. After clicking Show Calories Button it displays Calories

![display calories](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP3/documentation/displaycalories.png)

## 3. Watson Text to speech

![texttospeech](https://github.com/vp5dt/ICP_Assignment/blob/master/ICP3/documentation/displaycalories.png)


### References:- 

[1]. https://www.edamam.com/

[2]. https://www.ibm.com/watson/services/text-to-speech/




