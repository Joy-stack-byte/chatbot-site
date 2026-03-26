<!DOCTYPE html>

<html lang="vi">

<head>

&#x20; <meta charset="UTF-8">

&#x20; <title>Chatbot</title>

</head>

<body>



<script src="https://sf-cdn.coze.com/obj/unpkg-va/flow-platform/chat-app-sdk/1.2.0-beta.6/libs/oversea/index.js"></script>

<script>

&#x20; new CozeWebSDK.WebChatClient({

&#x20;   config: {

&#x20;     bot\_id: '7621454104413667381',

&#x20;   },

&#x20;   componentProps: {

&#x20;     title: 'Chatbot của tôi',

&#x20;   },

&#x20;   auth: {

&#x20;     type: 'token',

&#x20;     token: 'pat\_\*\*\*\*\*\*\*\*',

&#x20;     onRefreshToken: function () {

&#x20;       return 'pat\_\*\*\*\*\*\*\*\*'

&#x20;     }

&#x20;   }

&#x20; });

</script>



</body>

</html>

