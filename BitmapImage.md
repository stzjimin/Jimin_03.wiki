# BitmapImage 클래스  
  이미지 하나의 정보들을 담고있는 클래스 입니다.  
  이미지의 비트맵과 이름, 합쳐진 png파일에서 해당 이미지의 위치등을 가지고있습니다.  
  
### 변수  
  _bitmap = 이미지의 비트맵  
  _name = 이미지파일의 이름  
  _pixels = 이미지의 픽셀  
  _x = 합쳐진 png파일에서 이미지가 가지는 x값  
  _y = 합쳐진 png파일에서 이미지가 가지는 y값  
    
### 함수  
  BitmapImage(생성자)  
   클래스의 생성자는 String과 Bitmap의 변수를 하나씩 받아옵니다.  
  String변수는 _name, Bitmap변수는 _bitmap이 됩니다.  
  _pixels는 _bitmap의 width와 height를 곱하여 구합니다.  
  