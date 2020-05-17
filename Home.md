## Basic Information
- Domain: nagaokaplayers.org
- Hosting: Shifter
- WordPress Theme: Snow Monkey

## Directory Setting
[Secret Page](https://docs.google.com/spreadsheets/d/1IOF25V-yI6z6h9QsRhj8B8rZlDRP08klOr0yjklsp_c/edit#gid=2122292070)

## Site Settings
### Media Size
- thumbnail: 160
- medium: 400
- large: 1024

## GAS Sample Code
```
function sendform(e){
  var items = e.response.getItemResponses();
  var mailAdress = e.response.getRespondentEmail();
  
  //送信の件名
  var title = 'YOUR MAIL TITLE';
  
  //送りたいメールアドレス
  var toSend = 'YOUR MAIL ADDRESS';
  
  //本文
  var msg = ''; //Keep Blank
  msg += 'YOUR ORIGINAL TEXT';
  
  //質問項目
  for (var i = 0; i < items.length; i++) {
    var item = items[i];
    var q = item.getItem().getTitle();
    var a = item.getResponse();
    msg += q + ': \n' + a + '\n\n';
  }
  
  //
  GmailApp.sendEmail(
    toSend, title, msg,
    {
      name:'YOUR MAIL SEND NAME', //送信元メールの名前
      replyTo: mailAdress //返信先
    }
  );
}
```