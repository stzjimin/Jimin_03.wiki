# Packer 클래스  
DataLoader에서 가져온 이미지들로 구성된 BitmapImage의 Vector배열을  
하나의 비트맵으로 합쳐주기 위한 클래스 입니다.  
SpritePacker의 핵심이되는 클래스이며 합치는 알고리즘은 Maxrect알고리즘을 사용하였습니다.  
  
## 변수  
MaxWidth = 합쳐질 비트맵이 가질 수 있는 길이의 최대값을 가지고있는 상수  
MaxHeight = 합쳐질 비트맵이 가질 수 있는 높이의 최대값을 가지고있는 상수  
_dataQueue = [DataLoader](https://github.com/stzjimin/Jimin_03/wiki/DataLoader)의 _dataStack을 받게될 변수  
_currentPackedData = Packer클래스가 현제 패킹중인 데이터  
_changeFunc = _currentPackedData에 더이상 이미지가 들어갈 자리가 없을 때 호출되는 함수  
_count = _currentPackedData에 들어갈 자리가없어서 _dataQueue에서 가장 뒤쪽으로 넘어간 이미지의 개수  
_spaceArray = _currentPackedData에 남아있는 공간을 가지고있는 Rectangle의 백터배열  
  
## 함수  
### Packer(생성자)  
Packer클래스의 생성자입니다.  
Packer클래스의 객체가 생성될 때 인자로 받은 함수를 _changeFunc에 넣어줍니다.  
  
### initPacker  
Packer클래스가 새로운 _currentPackedData를 만들기 위한 준비를 할 때 호출되는 함수입니다.  
이 때 _dataQueue에 값을 할당 해주며 initPackedData를 호출해줍니다.  
  
### initPackedData  
Packer가 새로운 이미지위에 패킹을 시작할 때 호출되는 함수입니다.  
_dataQueue를 면적으로 정렬해주며 _count, _spaceArray, _currentPackedData를 초기화해줍니다.  
  
### addImage  
_dataQueue에서 가장 앞쪽에 있는(가장 면적이 큰)이미지 하나(bitmapImage)를 가져와서 _currentPackedData에 패킹해주는 함수입니다.  
_spaceArray안에 있는 공간들과 비교를 한 후 bitmapImage가 들어갈 수 있는 공간에 넣어줍니다.  
이미지를 합친 후에는 searchIntersects함수를 호출해서 해당 이미지와 겹쳐지는 공간을 분할해줍니다.  
  
### searchIntersects  
남은 공간을 가지고있는 Rectangle의 Vector배열(spaceArray)과 추가된 이미지가 들어간 공간을 가지고있는 Rectangle(imageRect)을 하나씩 인자로 받습니다.  
spaceArray에서 imageRect와 겹쳐지는 부분이 있는 공간들을 검사하여 겹쳐지는 부분을 기준으로 해당 공간을 다시 분할합니다.  
모든 검사가 끝난 후에는 removeContains함수를 호출합니다.  
  
### removeContains  
searchIntersects에서 공간의 분할이 끝난 spaceArray를 받아와서 공간들 중 다른공간에 완전히 포함이되는걸 찾아 제거해주는 함수입니다.
다른공간에 완전히 포함이 된다면 해당공간은 무의미한 공간이므로 제거해줌으로써 이미지가 들어갈 공간을 찾는 연산의 효율을 높여줍니다.