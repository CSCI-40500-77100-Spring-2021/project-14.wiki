## Password Encryption

Previously in our landing-page in the [microservice](https://protected-dawn-84514.herokuapp.com/), we had added two fields for refister/login. First the user **email** field and secondly the **password** field. 

For this assignment, we made the password field in our cloud database encrypted using `mongoose-encryption` npm package. [This package](https://www.npmjs.com/package/mongoose-encryption) encrypts a database field(s) using `AES-256-CBC` and the authentication is performed using `HMAC-SHA-512.`This encrypts the JSON data received into a binary string and stores it in `_ct` field. To decrypt when the user logs in, the `_ct` field is deciphered, the JSON is parsed, and the individual fields go back to the document as their original data types typed by the user while signingup.

This is how I added the password encryption feature:
1. In my terminal window I installed the package using `npm i mongoose-encryption`
1. In my app.js file, I added following lines:
* * `const encrypt = require("mongoose-encryption");`
* * Made our `gameSchema` a `mongoose.Schema` from a regular js object
* * Add the required plugin and identify program with the "password" field for encryption 

Here is a comparison in pictures. The left one, is the database before encryption and the right one is the database after encryption. **All data was removed after taking the screenshots.**

![Before](https://github.com/CSCI-40500-77100-Spring-2021/project-14/blob/main/IMG_2316.jpg)
![After](https://github.com/CSCI-40500-77100-Spring-2021/project-14/blob/main/IMG_2317.jpg)
