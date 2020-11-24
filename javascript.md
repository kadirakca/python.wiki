```
var bs=3; // Beraberlik sayısı
var ss=8; // Sürpriz sayısı
var so=31;  // Sürpriz oranı



function getRandomInt(max) {
  return Math.floor(Math.random() * Math.floor(max));
}

var macNumarasi=1;
function getRandom(a,b,c) {
  var foo = new Array(100);
 
  for (var i=0; i<a; i++ ) {
    // İkinci boyut ekle
    foo[i] = new Array(2);
    // Maç sonucunu 1. sütuna yerleştir.
    foo[i][0] = 1;
    // Sürpriz ise ikinci sütuna s yaz değilse 0 yaz.
    if(a < so) {    //Sürpriz oranı
      foo[i][1] = "s";
    } else {
      foo[i][1] = "n";
    }
    
    
    
  }
  for (i=a; i<a+b; i++ ) {
      // İkinci boyut ekle
    foo[i] = new Array(2);
    // Maç sonucunu 1. sütuna yerleştir.
    foo[i][0] = 0;
    // Sürpriz ise ikinci sütuna s yaz değilse 0 yaz.
    if(b < so) {   //Sürpriz oranı
      foo[i][1] = "s";
    } else {
      foo[i][1] = "n";
    }
  }
  for (i=a+b; i<a+b+c; i++ ) {
      // İkinci boyut ekle
    foo[i] = new Array(2);
    // Maç sonucunu 1. sütuna yerleştir.
    foo[i][0] = 2;
    // Sürpriz ise ikinci sütuna s yaz değilse 0 yaz.
    if(c < so) {    //Sürpriz oranı
      foo[i][1] = "s";
    } else {
      foo[i][1] = "n";
    }
  }
  //0 ile 100 arasında bir sayı oluştur.
  var indis=getRandomInt(100);

  // console.log("slot :"+indis);
  console.log(macNumarasi+".maç : " +foo[indis]);
  macNumarasi++;
  return foo[indis];
}




var array=[
  getRandom(25,30,45), //1
  getRandom(40,30,30),  //2
  getRandom(40,30,30),  //3
  getRandom(25,30,45),  //4
  getRandom(65,20,15),  //5
  getRandom(25,25,50),  //6
  getRandom(30,30,40),  //7
  getRandom(30,30,40),   //8
  getRandom(30,30,40),   //9
  getRandom(0,0,100),   //10
  getRandom(100,0,0),  //11
  getRandom(25,25,50),   //12
  getRandom(20,20,60),   //13
  getRandom(0,0,100),    //14
  getRandom(32,32,36)    //15
];



// Sürprizleri hesapla
var counts = 0;
for(var i = 0; i < array.length; ++i){
  if(array[i][1] == "s")
      counts++;
}
console.log("Sürpriz sayısı : " + counts);

var count = 0;
for(var i = 0; i < 9; ++i){
  if(array[i][0] == 0)
      count++;
}
console.log("Beraberlik sayısı : " + count);
// console.log(x);
// console.log(array);

if (count!==bs || counts !==ss) {
  location.reload();
 
} else {
  
  console.log(array);
  // Çıktı Al
 
  

}
```