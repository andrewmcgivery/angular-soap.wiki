Welcome to the angular-soap wiki!
## $soap.setCredentials(username, password)
Implementation of this method on angular.soap.js:
...
setCredentials: function(username, password){
			SOAPClient.userName = username;
			SOAPClient.password = password;
		}
Change "SOAPClient.username" for "SOAPClient.userName" and the basic http authentication work.
