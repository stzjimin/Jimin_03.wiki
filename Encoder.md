# Encoder 클래스  
[PackedData](https://github.com/stzjimin/Jimin_03/wiki/PackedData)를 이용하여 png파일과 xml파일을 생성하는 클래스입니다.  
  
## 변수  
binaryReg = 2진수가 2의 제곱수인지 아닌지 판단하기위해 쓰일 정규식  
fileReg = 파일의 이름에서 확장자를 제거할 때 사용될 정규식  
  
## 함수  
### startEncode  
[PackedData](https://github.com/stzjimin/Jimin_03/wiki/PackedData)의 Vector배열을 받아와서 구성요소 하나당  png파일과 xml파일을 하나씩 생성합니다.  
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