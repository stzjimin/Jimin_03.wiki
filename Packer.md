# Packer 클래스  
DataLoader에서 가져온 이미지들로 구성된 BitmapImage의 Vector배열을  
하나의 비트맵으로 합쳐주기 위한 클래스 입니다.  
SpritePacker의 핵심이되는 클래스이며 합치는 알고리즘은 Maxrect알고리즘을 사용하였습니다.  
  
## 변수  
MaxWidth = 합쳐질 비트맵이 가질 수 있는 길이의 최대값을 가지고있는 상수  
MaxHeight = 합쳐질 비트맵이 가질 수 있는 높이의 최대값을 가지고있는 상수  
_packedDataVector = PackedData의 Vector배열입니다.(합쳐지는 이미지가 여러개일 때를 위하여 백터배열에 담습니다.)  
_dataQueue = [DataLoader](https://github.com/stzjimin/Jimin_03/wiki/DataLoader)의 _dataStack을 받게될 변수  
  
## 함수  
### Packer(생성자)  
Packer클래스의 생성자입니다.  
Packer클래스의 객체가 생성될 때 _packedDataVector가 생성됩니다.  
  
### goPacking  
인자로 BitmapImage의 Vector배열을 받아오며 이를 _pixels로 정렬한걸 _dataQueue에 넣습니다.  
그 후 Maxrect알고리즘으 패킹을 하는 startPacking함수를 호출합니다.  
  
### startPacking  
Maxrect알고리즘으로 직접적인 패킹을 하는 함수입니다.  
함수가 한번 실행될 때마다 [PackedData](https://github.com/stzjimin/Jimin_03/wiki/PackedData)가 하나씩 만들어지며 _packedDataVector에 이를 담습니다.  
패킹알고리즘으로는 Maxrect를 사용하고 있으며 이미지들이 픽셀단위로 정렬되어 있기 때문에 들어갈 자리가 없는 이미지의 경우 _dataQueue의 마지막으로 다시 보냅니다.  
모든 이미지들이 들어갈 공간이 있는지 검사 된 후에 남아있는 이미지가 있다면 apply메소드를 이용하여 함수를 다시 호출합니다.  
이미지 하나를 넣고 난후에는 항상 공간들 중 다른 공간에 완전히 포함되는 공간을 찾은 후 해당 공간을 없애주는 작업을 합니다.  
  
### searchIntersects  
남은 공간을 가지고있는 Rectangle의 Vector배열(spaceArray)과 추가된 이미지가 들어간 공간을 가지고있는 Rectangle(imageRect)을 하나씩 인자로 받습니다.  
spaceArray에서 imageRect와 겹쳐지는 부분이 있는 공간들을 검사하여 겹쳐지는 부분을 기준으로 해당 공간을 다시 분할합니다.  
모든 검사가 끝난 후에는 removeContains함수를 호출합니다.  
  
### removeContains  
searchIntersects에서 공간의 분할이 끝난 spaceArray를 받아와서 공간들 중 다른공간에 완전히 포함이되는걸 찾아 제거해주는 함수입니다.
다른공간에 완전히 포함이 된다면 해당공간은 무의미한 공간이므로 제거해줌으로써 이미지가 들어갈 공간을 찾는 연산의 효율을 높여줍니다.