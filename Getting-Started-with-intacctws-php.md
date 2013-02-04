# Introduction
intacctws-php is a set of php classes that "wrap" the Intacct API for invocation over Web Services.  The objective of these classes is to unburden developers from dealing with the mechanics of communicating with Intacct and from generating and reading Intacct XML documents.  By including these classes in your integration project, you should be able to interact with Intacct using a few simple methods.
# The Basic Mechanics
The two classes you really care about are api_session and api_post.  To talk to Intacct, you must first instantiate an api_session object and call one of the two connection methods: connectCredentials and connectSessionId.

`include_once('api_session.php');`
`include_once('api_post.php');`
`$sess = new api_session();`
`// Ideally, your script will have been passed a valid session ID already.`
`//  If not, you'll need to use the connectCredentials() method.`
`$sess->connectSessionId($someSessionId, $senderId, $senderPassword);`

Now that you have a session object, you can all any of the methods for interacting with records.  For example, if you want to retrieve a GLACCOUNT object you would call this code:

`$glAcctObj = api_post::readByName('glaccount', '1001', 'RECORDNO,TITLE,NORMALBALANCE', $sess);`
`var_export($glAcctObj);`

This code would result in something like this:
``array ( 'RECORDNO' => '127', 'TITLE' => 'First Republic Cash', 'NORMALBALANCE' => 'debit', )``
