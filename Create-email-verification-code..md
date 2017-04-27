You can use the crypto library for generating a token (Crypto Node.js v5.7.0 Manual & Documentation).

For example, assuming you have the email address of the user in user.email:

var crypto = require('crypto');

//generate authentication token
var seed = crypto.randomBytes(20);
var authToken = crypto.createHash('sha1').update(seed + user.email).digest('hex');

The rest of your question has been answered in other answers.