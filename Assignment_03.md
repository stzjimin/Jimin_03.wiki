# Assignment_03 클래스  
원래 메인클래스인 Assignment_03은 사용자에게 보여지는 화면을 담당하는 것만 하여 규모를 작게만들려고 했으나  
초기 설계와는 버튼도 많아지고 그에 따라서 리스너와 담당하는 기능도 많아졌습니다.  
이부분을 깔끔하게 정리하고싶었는데 마지막날에 기능을 많이 추가하는 바람에 시간이 부족하여 깔끔하지 못하게 되었습니다.  
일단 해당 클래스는 사용자의 버튼입력 및 사용자가 보여지는 화면전체를 담당하는 클래스 입니다.  
  
## 변수  
_frameLate = 자동패킹에 쓰여지며 해당 상수의 조정으로 자동패킹시에 속도를 조절할 수 있습니다.  
  
_packer = Packer클래스의 객체  
_encoder = Encoder클래스의 객체  
_dataLoader = DataLoader클래스의 객체  
_file = 입력폴더와 출력폴더 선택시 파일의 경로설정을 위해 필요한 File객체  
_progressText = 초기의 텍스트와 로드시 보여주는 텍스트를 위해 필요한 TextField객체  

_imageAddButton = stack에 남아있는 이미지중 하나를 가져와서 화면에 뿌려주는 버튼  
_encodeButton = 현제 사용자가 보고있는 화면을 png파일과 xnl파일로 추출하는 버튼  
_autoPackButton = stack에 남아있는 모든 이미지를 차례로 패킹해주는 버튼  
_packedImageUpButton = 현제 사용자가 보고있는 화면을 다음 화면으로 전환하는 버튼  
_packedImageDownButton = 현제 사용자가 보고있는 화면을 이전 화면으로 전환하는 버튼  
_selectInputDirectoryButton = 패킹할 이미지가 있는 폴더를 선택하는 버튼  
_selectOutputDirectroryButton = 패킹된 이미지가 저장되는 폴더를 선택하는 버튼  
  
_backGround = 패킹된 이미지의 Sprite를 자식으로 가지는 Sprite객체(_currentCanvas를 자식으로 가집니다)   
_currentCanvas = 현제 사용자가 보고있는 화면의 Sprite객체  
_currentCanvasCount = 현제 사용자가 보고있는 화면의 인덱스 번호  
_maxCanvasCount = _backGround의 최대인덱스 번호  
_frameCounter = 자동패킹시에 사용되는 변수입니다. addImage가 한번 호출된 후 넘어가는 프레임의 개수를 측정합니다.  
  
_packFlag : 현제 패킹할수있는 이미지가 있는지 여부를 나타내는 플래그  
_dataNumText : stack에 남아있는 이미지의 개수를 보여주기위한 TextField객체  
  
## 함수  
### Assignment_03(생성자)  
Assignment_03클래스의 생성자입니다. 메인 클래스이기에 프로그램시작시에 객체가 생성되며, 이 때 각종 버튼들을 생성및 배치합니다.  
초기에는 중앙에 입력폴더 선택 버튼이 나오게 되고, 입력폴더의 선택이 끝나면 중앙부분은 패킹되는 이미지를 보여주게됩니다.  
  
### onClickInputButton  
입력폴더선택 버튼이 클릭될 경우 호출되는 함수입니다.  
버튼이 클릭 되면 폴더선택을 위한 창을 하나 띄우고 해당 창에대한 이벤트리스너를 추가시켜줍니다.  
폴더선택창에서 '폴더선택'버튼을 누를경우 onClickInputSelectButton함수를 호출합니다.  
  
### onClickInputSelectButton  
입력폴더선택으로 인해 생겨난 폴더선택창에서 '폴더선택'버튼을 눌렀을 경우 호출되는 함수입니다.  
폴더선택이 끝나면 _file에 저장되있는 경로를 이용하여 해당폴더의 이미지를 로드합니다.  
이 때 DataLoader클래스를 생성하여 로드가 되며 _encoder에서 initEncoder함수를 호출합니다.  
  
### onClickOutputButton  
출력폴더선택 버튼이 클릭될 경우 호출되는 함수입니다.  
입력폴더선택과 마찬가지로 클릭이 될 경우 폴더선택을 위한 창을 하나 띄우고 해당 창에대한 이벤트리스너를 추가시켜줍니다.  
출력폴더는 선택장에서 '폴더선택'을 누를경우 onClickOutputSelectButton함수를 호출합니다.  
(여기에서 조금 궁금한 점이 있는데 두 이벤트 리스너는 사실상 폴더경로를 가지기위한 변수인 _file에 추가가 되고 같은 타입의 이벤트 리스너입니다. 그렇다면 함수onClickOutputSelectButton과 함수onClickInputSelectButton, 이 함수를 묶어서 하나의 함수로 만들어서 들어오는 event를 비교하여 하는 방법이 맞는지 아니면 지금처럼 따로 함수를 만드는게 맞는지 궁금합니다.)  
  
### onClickOutputSelectButton  
(함수명이 너무 기네요.)  
출력폴더선택창에서 '폴더선택'버튼을 누를경우 호출되는 함수입니다.  
받아오는 폴더경로를 통하여 Encoder클래스의 setEncodeDirectory함수를 호출합니다.  
  
### completeDataLoader  
_dataLoader가 데이터를 모두 완료하면 호출되는 함수입니다.  
로딩이 완료되면 해당 데이터를 Packer클래스의 initPacker함수의 인자로 넘겨줍니다.  
그 후 패킹되는 화면을 보여주기위하여 화면을 준비합니다.  
  
### onClickUpButton  
_packedImageUpButton을 클릭했을 때 호출되는 함수입니다.  
현제보고있는 화면에서 다음 화면으로 전환시켜줍니다.  
화면을 나누는 기준은 패킹이된 이미지하나를 기준으로 합니다.  
가장 마지막화면은 현제 패킹중인 이미지의 화면이됩니다.  
  
### onClickDownButton  
_packedImageDownButton을 클릭했을 때 호출되는 함수입니다.  
현제보고있는 화면에서 이전화면으로 전환시켜줍니다.  
  
### onClickAutoButton  
자동패킹버튼을 눌렀을 경우 호출되는 함수입니다.  
호출되면 현제보고있는 화면을 패킹이진행되고있는 화면으로 전환시켜주며 _imageAddButton에 EnterFrame에 대한 이벤트 리스너를 추가시켜줍니다.  
  
### enterFrame  
_imageAddButton에 EnterFrame에 대한 이벤트 리스너가 추가되어있을 때 프레임이 넘어갈 때 마다 호출되는 함수입니다.  
이 함수는 프레임이 넘어갈 때마다 _frameCounter를 증가시켜주며 _frameCounter가 _frameLate에 도달하면 addImage함수를 호출합니다.  
  
### onClickAddButton  
이미지추가버튼이 클릭이 될 때 호출되는 함수입니다.  
호출되면 addImage함수를 호출해줍니다.  
  
### addImage  
현제 패킹되고있는 화면에 이미지를 하나 추가시켜주는 함수입니다.  
현제 화면을 이미지가 추가되어야하는 화면으로 준환시켜준 뒤 이미지를 하나 추가시켜줍니다.  
추가시켜준 뒤 dataStack에 남아있는 이미지가 없다면 _imageAddButton과 _autoPackButton을 잠금시켜줍니다.  
  
### onClickEncodeButton  
'현제상태로 패킹'버튼을 눌렀을 때 호출되는 함수입니다.  
preEncode함수를 호출해줍니다.  
  
### preEncode  
현제 화면을 패킹이 되어야하는 화면으로 전환시켜준 뒤 setCanvas함수를 호출해줍니다.  
  
### setCanvas  
합쳐지는 비트맵데이터를 초기화하고 새로운 비트맵에 합치기 시작할 때 호출되는 함수입니다.  
기존에 화면을 보여주고있던 Sprite는 제거하고 새로운 Sprite로 교체해주며 해당 Sprite를 _currentCanvas에 넘겨줍니다.  
  
### encode  
실질적으로 인코딩에 들어가기위한 함수입니다.  
Encoder클래스의 encodeFromData를 호출하며 dataStack에 남은 데이터가 있다면 Packer클래스의 initPacker함수를 호출해줍니다.  
파일을 만드는 과정이 끝나면 아무것도 없는 화면을 encode하는것을 방지하기 위하여 _encodeButton을 잠금시켜줍니다.  