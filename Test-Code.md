```JS
var email = "Aaron@freemote.com ";
var password = "helloworld";
var tweets = [
    {content: 'im hungry', timestamp: Date.now() - 10000}, 
    {content: 'just got to mcdonalds', timestamp: Date.now() - 5000},
    {content: 'finished eating', timestamp: Date.now()}
];
function encrypt(pw) {
    return pw.split('').map(char => char.charCodeAt(0) + 10).join('')
}




function loopTweets(){
    
    for (let key in tweets){ 
       let loop = JSON.stringify(tweets[key])

       console.log(loop)
    }
}


var requestObject = {
    // to-do: add an email property (using the variable above)
    email: email.toLowerCase().replace(/ /g,''),
    
    // to-do: add a password property "encrypted" (with the encrypt function above)
    password: encrypt(password),
    
    
    tweets:{
        //loopTweets(loop)
    }
    
    
}





 console.log(requestObject)

 console.log(JSON.stringify(requestObject))
 console.log(loopTweets())

```
