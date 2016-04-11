# PackedData 클래스  
하나로 합쳐진 SpriteSheet에 대한 정보를 담고있는 클래스입니다.  
합쳐진 이미지의 비트맵, width와 height등을 가지고있습니다.  
  
## 변수  
_packedBitmapData = 합쳐진 이미지의 비트맵데이터  
_packedImageQueue = 해당 이미지에 합쳐진 기존의 이미지들의 BitmapImage에 대한 Vector배열  
_packedBitmapWidht = 합쳐진 이미지의 길이  
_packedBitmapHeight = 합쳐진 이미지의 높이  
  
## 함수  
### PackedData(생성자)  
PacekdData의 생성자 생성될 경우 합쳐지는 이미지가 가질수 있는 길이와 높이의 최대값을 받아옵니다.  
받아온 최다값으로 _packedBitmapData를 생성하여 밑바탕이 될 비트맵데이터를 생성합니다.  
다시 생각해보니 _packedImageQueue도 생성자에서 초기화를 해줘야 합니다.!!  
후에 참조된 곳에서 push를 사용하여 삽입을 하기때문에 생성자에서 초기화가 필요합니다.  
