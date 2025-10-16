![alt text](image-1.png)


## String 
## Methods
## Number 

![](https://media.istockphoto.com/id/1309893470/ru/%D0%B2%D0%B5%D0%BA%D1%82%D0%BE%D1%80%D0%BD%D0%B0%D1%8F/%D1%87%D0%B5%D0%BB%D0%BE%D0%B2%D0%B5%D0%BA-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%87%D0%B8%D0%BA-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%81%D1%82-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%D1%8E%D1%89%D0%B8%D0%B9-%D0%BD%D0%B0%D0%B4-%D0%B2%D0%B5%D0%B1-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%BE%D0%B9-%D0%B2-%D0%B2%D0%B8%D1%80%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B9-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B5.jpg?s=612x612&w=0&k=20&c=z_0yQ93sqCkKc_4Nt9I4G1i-asLxXfMDsiDhopmCxXE=)
### String ba 3 namud judo mewavad 
#### 1
 let a=" hello" ;;resletat hello => stringi prastou ki bo istifodai " " mewavad ;
#### 2 
let a=' hello';;resletat  hello => stringi prastou ki bo istifodai ' ' mewavad ;
#### 3 
let a="idibou"
let b='salom',${ a } hush omadi;;resletat salom idibou hush omadi => stringi template literals nom dorad 
   ![alt text](image.png)

## Methods jist dar js
#### metot 1 bloki kod ast ki dar on funksieho bahwida wudaast ba fared kardani on ijrowudani egon kod

 ### Methods js 
 charAt() ва at()
 toString()
 concat()
 trim()
 includes()
 indexOf() ва lastIndexOf()
 replace() ва replaceAll()
 substring() ва slice()
 split()
 toLowerCase() ва toUpperCase()


 ### charAt() va at()
 ##### bargardodani harf az satr bo niwondodani indeks
 #### charAt() az at() ji vark dorad 
 ##### charAt() minusara kabul karda nametavonad va at() bowad minusara kabul mekunad 

##### charAt()
let a="salom"
cons0le.log(0)//s

##### at()
let a="salom"
cons0le.log(-1)//m

### toString() 
##### ba string tabdil dodan 
let a=123
console.log(toString(a))//"123"

### concat()
##### ekjand satro ekjo mekunad 
let a="hello";
let n="idiou"
console.log(a.concat(" " b))// salom idibou


### trim()
##### prabeli satro az aval va az ohir ud mekynad 
let a="   salom   ";
cansole.log(trim())// "salom"

### includes()
##### mebina ki hamin harf dar hamon satr hast e ne 
let a="salom"
console.log(a.includes(l))//true

### indexOf() ва lastIndexOf()
##### joui (indeksi) avalin e ohironi 1 kismi satro niwon meta
let a="idibou"
cansole.log(a.idesof("i"))//0
cansole.log(a.idesof("i"))//2

### replace() ва replaceAll()
##### kismhoi satro ivaz mekunad 
let a=" salom alek ustod";
console.log(a.replace("salom " asalom,))//"asalom alek ustod"
console.log(a.replaceALL("salom " asalom,))//"asalom asalom asalom"

### substring() ва slice()
##### kismi buridani satr az indeks to indeks
let a="idiboy"
console.log(a.substring(0,4))//idib
onsole.log(a.slike(2))//iboy

### split()
##### satro ba masif taksim mekynad 
let a="salom,alek ustod"
let arr=a.split(",")
console.log(arr)//"salom","alek","ustod";

### toLowerCase() ва toUpperCase()
##### ba harfi kalon va hurd tabdil medihad 
let a = "Salom";
console.log(a.toUpperCase()); // "SALOM"
console.log(a.toLowerCase()); // "salom"