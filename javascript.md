### jsで作ったページ

* [いい買い物の日](http://topic.auctions.yahoo.co.jp/promo/goodsh/)
* [自動車リニューアル](http://car.auctions.yahoo.co.jp/car_promo/renewal/)
* [自動車カテゴリページ](http://list1.auctions.yahoo.co.jp/jp/26360-category.html)


### jQuery

* [https://jquery.com/](https://jquery.com/)
* [jQuery日本語リファレンス](http://semooh.jp/jquery/)
* [Google CDN](https://developers.google.com/speed/libraries/#jquery)

```
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.0.0/jquery.min.js"></script>
```

### jsを書いてみよう

##### アラート
```
<script type="text/javascript">
alert("アラート");
</script>
```

##### コンソールログ
```
<script type="text/javascript">
console.log("コンソールログ");
</script>
```



### jQueryを使ってjsを書いてみよう

##### コンソールログ$
```
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.0.0/jquery.min.js"></script>
<script type="text/javascript">
console.log($);
</script>
```

##### コンソールログ$("wrapper")
```
<script type="text/javascript">
console.log($("#wrapper"));
</script>
```

##### hide()
```
<script type="text/javascript">
$("#wrapper").hide();
</script>
```

##### fadeIn()
```
<script type="text/javascript">
$("#wrapper").hide();
$("#wrapper").fadeIn(1000);
</script>
```


### モーダル
* [http://kwski.net/jquery/787/](http://kwski.net/jquery/787/)

##### jsを追加で記入
```
<script src="jquery.leanModal.min.js" type="text/javascript">
<script type="text/javascript">
$(function() {
    $( "a[rel*=leanModal]").leanModal({
        top: 40,                     // モーダルウィンドウの縦位置を指定
        overlay : 0.5,               // 背面の透明度 
        closeButton: ".modal_close"  // 閉じるボタンのCSS classを指定
    });
}); 
</script>
```


##### htmlを追加

```
<div id="modal1" class="modal"><div class="modalInner"><img src="images/work01.jpg"></div></div>
<div id="lean_overlay"></div>
```


##### cssを追加
```
.mocal{
  background: none repeat scroll 0 0 #FFFFFF;
  box-shadow: 0 0 4px rgba(0, 0, 0, 0.7);
  display: none;
  padding: 30px;
  width: 780px;
 }`
`#lean_overlay{
  position: fixed; z-index:100; 
  top: 0px;
  left: 0px;
  height: 100%;
  width: 100%;
  background: #000;
  display: none;
}
```

### ページトップへ

* [http://makasete-web.net/gototop-scroll]

```
<p class="pagetop"><a href="#wrap">トップ</a></p>`
```

```
$(document).ready(function() {
  var pagetop = $('.pagetop');
    $(window).scroll(function () {
       if ($(this).scrollTop() > 100) {
            pagetop.fadeIn();
       } else {
            pagetop.fadeOut();
            }
       });
       pagetop.click(function () {
           $('body, html').animate({ scrollTop: 0 }, 500);
              return false;
   });
});
```