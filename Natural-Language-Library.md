
# Natural Language Library

Welcome to the NLL wiki!

Natural language Library ହେଉଛି ଏକ Python ଲାଇବ୍ରେରୀ ଯାହା ଲୋକଙ୍କୁ ମାତୃଭାଷାରେ ପାଇଥନ୍ ସହିତ କୋଡ୍ କରିବାରେ ସାହାଯ୍ୟ କରେ | ସାଧାରଣ ଲୋକଙ୍କ ଉନ୍ନତି ପାଇଁ ଏହି ପ୍ରକଳ୍ପର ମୂଳ ଲକ୍ଷ୍ୟ | ଆମର ଲକ୍ଷ୍ୟ ହେଉଛି ଆଞ୍ଚଳିକ ଭାଷାରେ ଏକ ପାଇଥନ୍ ଲାଇବ୍ରେରୀ ସୃଷ୍ଟି କରିବା | ବିଭିନ୍ନ ସ୍ଥାନ ଏବଂ ବିଭିନ୍ନ ଭାଷାର ଲୋକମାନେ ପାଇଥନ୍ ପ୍ରୋଗ୍ରାମିଂ ଶିଖିବାରେ ସକ୍ଷମ ହେବେ ଏବଂ ସେମାନଙ୍କର ମାତୃଭାଷାରେ ସେମାନଙ୍କର କାର୍ଯ୍ୟ କରିପାରିବେ |


## HelloWorld.py

	ମୁଦ୍ରଣ("ନମସ୍କାର ବିଶ୍ୱବାସି")

## ଶୀଘ୍ର ଆରମ୍ଭ ପାଇଁ 

	wget 
	import 
	



	

## ମୁଖ୍ୟ ଶବ୍ଦଗୁଡ଼ିକର ସଂକ୍ଷିପ୍ତ ସମୀକ୍ଷା |

ଅଧିକ ବିବରଣୀ ପାଇଁ [wiki](https://github.com/TestGit642/NaturalLanguageLibrary/wiki) ଯାଞ୍ଚ କରନ୍ତୁ |

False `ମିଥ୍ୟା`

True `ସତ୍ୟ`

Input `ନିବେଶ`

Addition `ମିଶାଣ`

Substraction `ବିଯୁକ୍ତ`

Multiplication `ଗୁଣନ`

Division `ହରଣ`

Modulus  `ମାପାଙ୍କ`

Print `ମୁଦ୍ରଣ`

Help `ସାହାଯ୍ୟ`

IP Address `କମ୍ପ୍ୟୁଟର_ଠିକଣ`

System Name `କମ୍ପ୍ୟୁଟର_ନାମ`

Network Info `ନେଟୱର୍କ_ତଥ୍ୟ`

Current Directory `କେଉଁଜାଗା`

Processor Name `ସଞ୍ଚାଳକ`

Architechture `ସଞ୍ଚାଳକସଂସ୍କରଣ`

OS Details `ପରିଚାଳନାନାମସଂସ୍କରଣ`

Directory Details `କଣଅଛି`

File Size `ଓଜନ`




## Main method
A Python program doesn't required a main method. The form is just simple:
```
କମ୍ପ୍ୟୁଟର_ନାମ()
[Function]

ତୁମର କମ୍ପ୍ୟୁଟର ନାମ ହେଉଛି: DESKTOP-MRVFB7Q
[Output]

```
The simplest possible Python program that print something


```
ମୁଦ୍ରଣ("ନମସ୍କାର ବିଶ୍ୱବାସି")
```

## Statements

### Printing
The statement `ମୁଦ୍ରଣ` is used to print strings or variables.
Printing a string
```
ମୁଦ୍ରଣ "ଜୟ ସାଇରାମ |"
```
Printing a variable
```
ମୁଦ୍ରଣ myvar
```
### Input
The statement `ନିବେଶ` is used to take input from user.

### Declaring variables
Python supports Unicode. You can give any name to your variable, but it must not started with a number or any special characters. A value must be given to the variable when it is declared.
```
ପ୍ରଥମନାମ = ରାମ

ବୟସ = 15
```
#### Arithmetic operations
Plus
```
ଯୋଗ(),ମିଶାଣ()
```
Minus
```
ବିଯୁକ୍ତ()
```
Multiplication
```
ଗୁଣନ()
```
Division
```
ହରଣ()
```

All the arithmetic operations have the same precedence.

**Example** `ହରଣ(40,2)`

```
a=25
b=25
ମିଶାଣ(a,b)
```

## Sorting



Bubble sort
```
କ୍ରମ()
```
Merge sort
```
ଭାଗମିଶାଅକ୍ରମ()
```
Insertion sort
```
ବଡକ୍ରମ()
```
Selection sort
```
ଚୟନକ୍ରମ()
```

**Example** `ଭାଗମିଶାଅକ୍ରମ`
```
def ଭାଗମିଶାଅକ୍ରମ(unsorted_list):
   if len(unsorted_list) <= 1:
      return unsorted_list
# Find the middle point and devide it
   middle = len(unsorted_list) // 2
   left_list = unsorted_list[:middle]
   right_list = unsorted_list[middle:]

   left_list = ଭାଗମିଶାଅକ୍ରମ(left_list)
   right_list = ଭାଗମିଶାଅକ୍ରମ(right_list)
   return list(merge(left_list, right_list))
```

### Searching
These are different searching techniques that are being used .

Linear search
```
ଖୋଜିବା()
```
Binary search
```
ଶୀଘ୍ରଖୋଜିବା()
```
Jump search
```
ଅତିକ୍ରମକରିଖୋଜିବା()
```
Interpolation Search
```
ପ୍ରକ୍ଷେପ()
```
Fibonacci Search
```
ଫିବୋନାକ୍ସିସନ୍ଧାନ()
```

**Example** `ଖୋଜିବା`
```
def  ଖୋଜିବା(lys, element):
    for i in range (len(lys)):
        if lys[i] == element:
            return i
    return -1
```

## Platform and OS Module

For Help!
```
ସାହାଯ୍ୟ()
```
For File Size
```
ଓଜନ(ଫାଇଲ୍ ନାମ)
```
Files in folder
```
କଣଅଛି(ଫୋଲ୍ଡର ନାମ)
```
For Network Info
```
ମୁଦ୍ରଣ(ନେଟୱର୍କ_ତଥ୍ୟ)
```
For System Name
```
କମ୍ପ୍ୟୁଟର_ନାମ()
```
For IP address
```
କମ୍ପ୍ୟୁଟର_ଠିକଣା()
```
For Processor Name
```
ମୁଦ୍ରଣ(ସଞ୍ଚାଳକ)
```
For Platform Info
```
ମୁଦ୍ରଣ(ପରିଚାଳନାନାମସଂସ୍କରଣ)
```
## Feature examples
କମ୍ପ୍ୟୁଟର_ନାମ()


କମ୍ପ୍ୟୁଟର_ଠିକଣା()

```
ତୁମର କମ୍ପ୍ୟୁଟର ନାମ ହେଉଛି: DESKTOP-MRVFB7Q
ତୁମର କମ୍ପ୍ୟୁଟର ଠିକଣା ହେଉଛି: 172.108.101.51

```


### Print all the Network Information Regarding System that is being used
Input
```
ମୁଦ୍ରଣ ("ନେଟୱର୍କ_ତଥ୍ୟ")
```
Output
```


Gujarati

***
છાપો()=Print  #Chāpō
રોકાણ()=Investment #Rōkāṇa
વત્તા()=Plus #Vattā
મિશ્રણ()=Mix #Miśraṇa
વધુમાં()=In addition #Vadhumāṁ 
બાદબાકી()=Minus #Bādabākī
અક્ષમ()=Disabled #Akṣama
ગુણાકારા()=Multiplication #Guṇākārā
ભાગવું()=Divide  #Bhāgavuṁ
વિભાજન()=Split #Vibhājana
લસાઅ()=lcm  #Lasā'a
ગૂસાઅ()=hcf  #Gūsā'a
વિપરીતઅક્સરો()=Contrasts  #Viparīta'aksarō
વિરુદ્ધસાયુંછે()=The opposite is true #Virud'dhasāyun̄chē
પ્રથમમોટાશબ્દ()=The first big word #Prathamamōṭāśabda
ઘણાબધાસબડો()=Too many 	#Ghaṇābadhāsabaḍō
મૂડીકરણ()=Capitalization	#Mūḍīkaraṇa
મોટુંપાત્ર()=Capable		#Mōṭumpātra
બધાશબ્દોઅનેસંખ્યાઓ()=All words and numbers 	#Badhāśabdō'anēsaṅkhyā'ō
સૌથીમોટી()=biggest 		#Sauthīmōṭī
ઈખાલીશબ્દત()=alphabet	#Īkhālīśabdata
એખાલીસપ્રખ્યાતછે()=digit	#Ēkhālīsaprakhyātachē
તેઅહિયાંછે()=Here it is	#Tē'ahiyān̄chē
ઇસાનમૂળાક્ષરો()=lower		#Isānamūḷākṣarō
ઇલોકેલ્ક્યુલસ()=Elocalculus	#Ilōkēlkyulasa
આજગ્યા()=Today		#Ājagyā
ઉપલા()=Upper		#Upalā
ખુબનાનું()=Too much		#Khubanānuṁ
બધામાંબધું()=All in all	#Badhāmāmbadhuṁ
ડાબોડી()=Left		#Ḍābōḍī
જમણીતરફકાપો()=Cut to the right  #Jamaṇītaraphakāpō
ક્રમ()=Order		#Krama
મર્જક્રમ()=merge sort		#Marjakrama
નિવેશક્રમ()=insertion sort	#Nivēśakrama
પસંદગી્ક્રમ()=selection sort	#Pasandagīkrama
રેખીયશોધ()=linear search	#Rēkhīyaśōdha
દ્વિસંગીશોધ()=binary search	#Dvisaṅgīśōdha
કૂદીશોધ()=jump search	#Kūdīśōdha
ફિબોનાકીશોધ()=Fibonacci research	#Phibōnākīśōdha
વિસ્તરણશોધ()=Expansion Search	#Vistaraṇaśōdha
વજન()=weight			#Vajana
શુંછે()=what's that			#Śun̄chē
મનેખબરનથી()=i do not know		#Manēkhabaranathī
કઈજગ્યા()=somewhere			#Ka'ījagyā
સંચાલક()=manager			#San̄cālaka
સંચાલકસંસકરણ()=admin version	#San̄cālakasansakaraṇa
સંચાલકનામ()=admin name		#San̄cālakanāma
કમ્પ્યુટરનુંનામ()=computer name  	#Kampyuṭaranunnāma
પરિચાલનાનામબદલો()=Operational name changes	#Paricālanānāmabadalō
પરિચાલનાનામ()=Operating name		#Paricālanānāma
ખોટા()=wrong				#Khōṭā
તેસાચુંછે()=That's right			#Tēsācun̄chē
ઘડી()=devised				#Ghaḍī
પૂર્ણતારીખસમય()=Full date time		#Pūrṇatārīkhasamaya
તારીખ()=date				#Tārīkha
આખુંવર્ષ()=all year round			#Ākhunvarṣa
બારવર્ષ()=twelve years			#Bāravarṣa
સમય૧૨()=time 13				#Samaya12
કૂતરો()=dog					#Kūtarō
મેઘધનુષ્ય()=rainbow				#Mēghadhanuṣya
પાંડા()=panda				#Pāṇḍā
લંબચોરસ()=rectangle			#Lambacōrasa
તારો()=star				#Tārō
ષટ્કોણ()=hexagon				#Ṣaṭkōṇa
અષ્ટકોણ()=octagon				#Aṣṭakōṇa
બહુકોણ()=Polygon				#Bahukōṇa
જોડાણ()=connection				#Jōḍāṇa


# Bengali

***
print()=ছাপা         			    #Chāpā

+=যোগ()      			   #yoga
+=সংযোজন()   			  #Sanyōjana
-=বিয়োগ()      			   #Biẏōga
-=অক্ষম()      			   #Akṣama
*=গুণ()            			   #Guṇa
/=বিভক্তকরা() 			   #Bibhaktakarā
/=বিভাগ()        			   #Bibhāga
The opposite is true=বিপরীতসত্যা()              #Biparītasatyā
The first capital letter=প্রথমবড়অক্ষর()  #Prathamabaṛa'akṣara
Inverse characters=বিপরীতঅক্ষর()                   #Biparīta'akṣara
Lots of words=অনেকশব্দ()                                     #Anēkaśabda
input=নিবেস()  		            #Nibēsa
bubble sort=সাজান()                                                #Sājāna
merege sort=মার্জসাজান()                                        #Mārjasājāna
insertion sort=সন্নিবেশবাছাই()                           #Sannibēśabāchā'i
Selection sort= নির্বাচনবাছাই()                            #Nirbācanabāchā'i
find out =খুঁজেপাবে()                                                 #Khum̐jēpābē
binary search=দ্রুতঅনুসন্ধান()                                 #Druta'anusandhāna
jump search=মাধ্যমেঅনুসন্ধানকরুন()                   #Mādhyamē'anusandhānakaruna
Fibonacci search =ফিবোনাচিঅনুসন্ধান()        #Phibōnāci'anusandhāna
interpolation search=সম্প্রসারণ()               #Samprasāraṇa
Weight=ওজন()		         #Ōjana
What's up=কিখবর()			#Kikhabara
I don't know=আমিজানিনা()                        #Āmijāninā
False=মিথ্যা()    			#Mithyā
Full date=সম্পূর্ণতারিখ()         		#Sampūrṇatārikha
Lasagna=লাসাগনা()   			#Lāsāganā
Gasagu=গসাগু()			#Gasāgu
Pie=পাই()				#Pā'i
Square root=বর্গমূল()     		#Bargamūla
Gasagu=গসাগু()			#Gasāgu
Factory=ফ্যাক্টরিয়াল()		#Phyākṭariẏāla
Roundup=রাউন্ডআপ()  		#Rā'unḍa'āpa
Roundcom=রাউন্ডকম() 		#Rā'unḍakama
Decimal point=দশমিকবিন্দু()   		#Daśamikabindu
Decimal=দশমিক()			#Daśamika
datetime=ঘড়ি 			#Ghaṛi
dogs=কুকুর()			#Kukura
panda=পান্ডা()			#Pānḍā
Rainbow=রংধনু()			#Randhanu
Rectangle=আয়তক্ষেত্র()		#Āẏatakṣētra
they=তারা()			#Tārā
Hexagon=ষড়ভুজ()			#Ṣaṛabhuja
Octagon=অষ্টভুজ()			#Aṣṭabhuja
Polygon=বহুভুজ()			#Bahubhuja
Connection=সংযোগ()		#Sanyōga
help module=সাহায্য() 		#Sāhāyya
Capital letters=বড়হাতেরঅক্ষর() 	#Baṛahātēra'akṣara


# Punjabi
***


ਛਾਪੋ() =Print  	#Chāpō
ਨਿਬੇਸ() =input	 #Nibēsa
+ =ਜੋੜ() =Addition	 #Jōṛa
-=ਘਟਾਓ() =Minus 	#Ghaṭā'ō
-=ਅਯੋਗ() =Disabled  #Ayōga
*=ਗੁਣਾ()=Multiply	#Guṇā
/=ਭਾਗ()=Section 	#Bhāga
/=ਅਗਵਾ()=Division 	#Agavā
ਕਾਰਕੰਬੰਧੀ()=Functional #Kārakabadhī
ਪਾਈ() =pie function  #Pā'ī
ਵਰਗਮੂਲ() =Square root #Varagamūla
ਸਟ() =power	#Saṭa
ਗਸਾਗੁ() =hcf 	#Gasāgu
ਲਾਸਗਨਾ()=lcm	#Lāsaganā
ਪੂੰਜੀਕਰਣ()=Capitalization #Pūjīkaraṇa
ਵੱਡਾਕਿਰਦਾਰ()=Big character #Vaḍākiradāra
ਸਾਰੇਸ਼ਬਦਅਤੇਨੰਬਰ()= all numbers   #Sārēśabada'atēnabara
ਸਭਤੋਂਵੱਡਾ()=swapcase  	#Sabhatōnvaḍā
ਏਖਾਲਿਸ਼ਬਦਤ()=Absolutely	#Ēkhāliśabadata
ਏਖਾਲਿਸਮਸ਼ਹੂਰਹੈ()= digit	#Ēkhālisamaśahūrahai
ਪਛਾਣਕਰਤਾ()=Identifier	#Pachāṇakaratā
ਛੋਟਾ()= small		#Chōṭā
ਈਲੋਕਲਕੂਲਸ()=upper 		#Īlōkalakūlasa
ਖੱਬੇਹੱਥਵਾਲਾ()=Left-handed	#Khabēhathavālā
ਕਿੰਨੇਸ਼ਬਦ()=How many words	#Kinēśabada
ਉਲਟਾਅੱਖਰ()=Inversion	#Ulaṭā'akhara
ਪਹਿਲਾਸ਼ਬਦ()=The first word	#Pahilāśabada
ਬਹੁਤਸਾਰੇਸ਼ਬਦ()=Too many words	#Bahutasārēśabada
ਲੜੀਬੱਧ()=Sorted list	#Laṛībadha
ਕ੍ਰਮਬੱਧਅਭੇਦ()=Sort of difference #Kramabadha'abhēda
ਕ੍ਰਮਬੱਧਅਭੇਦ()=left list 	#Kramabadha'abhēda
ਕ੍ਰਮਬੱਧਅਭੇਦ()= right list	#Kramabadha'abhēda
ਸੰਮਿਲਨਲੜੀਬੱਧ() =insertionsort #Samilanalaṛībadha
ਚੋਣਲੜੀ()=Selection series	#Cōṇalaṛī
ਰੇਖਿਕਖੋਜ()=Linear search 	#Rēkhikakhōja
ਰੇਖਿਕਖੋਜ()=binary search	#Rēkhikakhōja
ਛਾਲਖੋਜ()=Jump search	#Chālakhōja
ਫਿਬੋਨਾਚੀਖੋਜ()=Find Fibonacci	#Phibōnācīkhōja
ਵਿਸਥਾਰ()=interpolation search #Visathāra
ਭਾਰ()=Weight		#Bhāra
ਕੀਹੋਰਿਹਾਹੈ()=What's up?	#Kīhōrihāhai
ਮੈਨੂੰਨਹੀਂਪਤਾ()=I do not know	#Mainūnahīmpatā
ਕਿਹੜੀਥਾਂ()=where		#Kihaṛīthāṁ
ਸੰਚਾਲਕ()=Moderator 	#Sacālaka
ਸੰਚਾਲਕਸਨਸਕਰਨ()=Moderator	#Sacālakasanasakarana
ਸੰਚਾਲਕਦਾਨਾਮ()=Moderator name  #Sacālakadānāma
ਕੰਪਿਊਟਰਦਾਨਾਮ()=Computer name  #Kapi'ūṭaradānāma
ਪਰਿਚਾਲਨਣਾਂਸੰਸਕਰਨ()=os name  #Kapi'ūṭaradānāma
ਪਰਿਚਾਲਨਦਨਾਮ()=Operational Name 	#Paricālanadanāma
ਝੂਠਾ()=False		#Jhūṭhā
ਸਤਯ()=Truth		#Sataya
ਘੜੀ()=The clock		#Ghaṛī
ਕੁੱਤਾ()=the dog		#Kutā
ਪੂਰੀਤਾਰੀਖ()=Full date	#Pūrītārīkha
ਮਦਦਕਰੋ()=help		#Madadakarō
ਪਾਂਡਾ()=panda		#Pāṇḍā
ਸਤਰੰਗੀਪੀਂਘ()=Rainbow		#Sataragīpīṅgha
ਆਇਤਕਾਰ()=Rectangle	#Ā'itakāra
ਤਾਰਾ()=Star		#Tārā
ਹੈਕਸਾਗਨ()=Hexagon		#Haikasāgana
ਅਸ਼ਟਭੁਜ()=Octagon		#Aśaṭabhuja
# ਬਹੁਭੁਜ()=Polygon		#Bahubhuja
# ਕਨੈਕਸ਼ਨ()=Connection	#Kanaikaśana
# ਹੋਸਟਨਾਮ()=Hostname		#Hōsaṭanāma
# ਨੈੱਟਵਰਕਿੰਗ()=Networking	#Naiṭavarakiga