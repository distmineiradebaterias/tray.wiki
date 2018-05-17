### Compatibility

* :white_check_mark: 2.1 | :white_check_mark: 2.0 | :no_entry: 1.9 | [...](Roadmap)

### Contents

The following guide is to help understand the techniques available for sending a specialized character encoding to a printer device which does not recognize UTF-8.  This is for [raw printing](what-is-raw-printing) only.

* [ESCPOS](#escpos) | [French](#escpos-western-european) | [Spanish](#escpos-western-european)| [Italian](#escpos-western-european) | [Portuguese](#escpos-western-european) | [German](#escpos-western-european) | [Greek](#escpos-greek) | [Vietnamese](#escpos-vietnamese) | [Tradional Chinese](#escpos-traditiona-chinese)

### Background

Character encoding, also known as a "codepage" or sometimes "character map" is a raw byte representation of a language's character set.  It's much like a custom font with the letters in (what would appear to be) incorrect places.

Why would someone use a codepage instead of UTF-8?  Well, put simply, most people wouldn't if they had a choice however the thermal printing industry (as well as several others) still has good, reliable hardware in the wild that doesn't offer UTF-8 support.  Chances are if you've received a receipt from a restaurant, store or gas station, it was printed in a raw codepage for your language.  For the US, this is often `CP-1252`, or more formally called `Windows-1252`.

Java 7 supports [about 130 encoding formats](https://docs.oracle.com/javase/7/docs/technotes/guides/intl/encoding.doc.html) which reside in `lib/rt.jar` and `lib/charsets.jar`.  Choosing the correct codepage is often dependent on strict requirements such as hardware limitations but each character set will have some history behind it which may help understand its usefulness to you or your company.

Character sets often start with `CP-xxxx`, `UTF-xxxx`, `IBM-xxxx` or `ISO-xxxx` although may have less-obvious names such as `Big5` (Traditional Chinese), `TCVN-3-1` (Vietnamese), etc.  Also, despite a device claiming a character set is supported, the diacritical marks may be incorrectly implemented for a particular language such as `CP-1258`, or may not render properly due to right-to-left style languages, such as Arabic.

***

### ESCPOS

The following section is written for ESCPOS capable printers.  Due to hardware and firmware differences, not all encodings and fonts are available on all ESCPOS compatible hardware.  Please consult your hardware manufacturer for determining compatibility.

#### ESCPOS Western European
Covers French, Spanish, Italian, Portuguese, German

```js
var config = qz.configs.create("Printer name", { encoding: 'CP1252' });   // Toggle CP1252 in Java

var data = [
   /* Toggle WPC1252 in ESCPOS */
   '\x1B' + '\x74' + '\x10',

   /* Sample French */
   'Voix ambiguë d\'un cœur qui, au zéphyr, préfère les jattes de kiwis\n',

   /* Sample Spanish */
   'Tendré que ir a España. ¿Cómo? Por avion.\n',

   /* Sample Italian */
   'L\'articolo è “uno”. Uno scontrino, perché? Perché la parola inizia per s più consonante.\n',

   /* Sample Portuguese */
   'Luís argüia à Júlia que «brações, fé, chá, óxido, pôr, zângão» eram palavras do português.\n',

   /* Sample German */
   'Köln ist größer als Garmisch Partenkirchen. Der Rhein ist länger als die Mosel.\n',

   /* Line Feeds */
   '\n\n\n\n\n'
];

qz.print(config, data);
```

#### ESCPOS Greek

```js
var config = qz.configs.create("Printer Name", { encoding: 'CP1253' });

var data = [
   /* Toggle CP1253 in ESCPOS */
   '\x1B' + '\x74' + '\x0E',

   /* Sample Greek Text */
   'Ταχίστη αλώπηξ βαφής ψημένη γη, δρασκελίζει υπέρ νωθρού κυνός\n';
];

qz.print(config, data);
```

#### ESCPOS Vietnamese
Since `2.0.6`

```js
var config = qz.configs.create(printer, {encoding: 'TCVN-3-1'})
var data = [
   '\x1B' +  '\x74' + '\x30' + // TOGGLE TCVN-3-1

   /* Sample Vietnamese */
   'Tiếng Việt, còn gọi tiếng Việt Nam hay Việt ngữ, là ngôn ngữ của người Việt (người Kinh) và là ngôn ngữ chính thức tại Việt Nam.\n'
];

qz.print(config, data);
```

#### ESCPOS Simplified Chinese example 1

Note: This example works with Fukun POS80 Printer (this printer comes with GB18030 as default code page; no ESC/POS command is necessary to change the code page).

Note2:  Simplified Chinese = Mandarin, much different from Traditional Chinese

```js

var config = qz.configs.create("Fukun", {encoding: 'GBK'});  //Toggle GBK in Java (GB18030 did not work) 

var printData = [
   '\x1B' + '\x40',
   //'\x1B' + '\x74' + '\x0E', 
   '这句话是简体中文',
   '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A',
   '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A',
   '\x1B' + '\x69'          // cut paper
];

qz.print(config, printData);
```
### ESCPOS Simplified Chinese example 2

Note:  This example works with Epson TM-T88VI printer with _special firmware update from Epson reseller_.  Please contact official Epson reseller for firmware update, as incorrect firmware update may damage printer.  Like Fukun printer, default codepage is GB18030, but Java encoding must be either GBK or GB2312 for Epson TM-T88VI with the firmware update.  To check default codepage, turn printer off, then press "feed" and turn printer on.  Read status under "Resident Character."  It should be:

"Alphanumeric"
"Simple Chinese"

```
 function printESCPOS() {
        var config = qz.configs.create("VI", {encoding: 'GBK'});  //Toggle GBK in Java (GB18030 did not work) 

        var printData = [
            '\x1B' + '\x40',
           '这句话是简体中文',
            '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A',
            '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A',
            '\x1B' + '\x69'          // cut paper
 
            
            
        ];

        qz.print(config, printData).catch(displayError);
    }
```

#### ESCPOS Traditional Chinese

Note: This example works with Fukun POS80 Printer (this printer comes with GB18030 as default code page; no ESC/POS command is necessary to change the code page).

Note2:  Traditional Chinese = Cantonese, much different from Simplified Chinese

```js

var config = qz.configs.create("Fukun", {encoding: 'GBK'});  //Toggle GBK in Java (GB18030 did not work) 

var printData = [
   '\x1B' + '\x40',
   //'\x1B' + '\x74' + '\x0E', 
   '艾德蒙 AOC E2450SWH 23.6吋\n',
   ' LED液晶寬螢幕特價$ 19900',
   '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + `'\x0A',`
   '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A' + '\x0A',
   '\x1B' + '\x69'          // cut paper
];

qz.print(config, printData);
```