# Encoder 클래스  
[PackedData](https://github.com/stzjimin/Jimin_03/wiki/PackedData)를 이용하여 png파일과 xml파일을 생성하는 클래스입니다.  
  
## 변수  
binaryReg = 2진수가 2의 제곱수인지 아닌지 판단하기위해 쓰일 정규식  
fileReg = 파일의 이름에서 확장자를 제거할 때 사용될 정규식  
_localPath = 패킹된 파일로 만들어진 png파일과 xml파일이 저장되는 경로  
_count = 패킹된 이미지의 개수(패킹되는 파일의 이름을 지정할 때 사용됩니다)
  
## 함수  
### initEncoder  
인자로 문자열 하나(libName)를 받아오게되며 해당 문자열로 _localPath를 구성해서 default저장경로를 설정해줍니다.  
  
### setEncodeDirectory  
인자로 문자열 하나(path)를 받아오게 되며 해당 문자열로 _localPath를 구성해서 저장경로를 변경해줍니다.   
  
### encodeFromData  
[PackedData](https://github.com/stzjimin/Jimin_03/wiki/PackedData)를 하나 받아와서 png파일과 xml파일을 하나씩 생성합니다.  
png파일은 [PackedData](https://github.com/stzjimin/Jimin_03/wiki/PackedData)의 _packedBitmapData를 이용하며  
xml파일은 _imageQueue를 이용합니다.  
png파일의 생성은 getPngEncode함수를 사용하고 xml파일의 생성은 getXmlEncode함수를 사용합니다.  
  
### getPngEncode  
[PackedData](https://github.com/stzjimin/Jimin_03/wiki/PackedData)와 파일명을 가진 String을 인자로 받아서 하나의 png파일을 생성합니다.  
파일명은 합쳐진이미지들이 있던 폴더명을 따서 짓습니다.  
png파일은 내문서에 생성됩니다.  
  
### getXmlEncode  
[BitmapImage](https://github.com/stzjimin/Jimin_03/wiki/BitmapImage)의 Vector배열과 파일명을 가진 String을 인자로 받아서 하나의 xml파일을 생성합니다.  
png파일과 마찬가지로 파일명은 합쳐진 이미지들이 있던 폴더명을 따서 짓고 내문서에 생성됩니다.  