# DataLoader 클래스  
지정한 폴더내부의 이미지들을 로드하기위한 클래스 입니다.  
이미지들은 BitmapImage로 백터배열에 차례로 저장됩니다.  
이 클래스는 starling에 있는 AssetsManager클래스를 참고하여 만들었습니다.  
  
## 변수  
_dataStack = 로드된 이미지들이 BitmapImage클래스로 저장되면 이를 담게될 백터배열  
_libName = 지정한 폴더의 이름  
_completeFunc = 폴더내의 이미지들이 모두 로드된 후 실행될 외부 함수  
_assetLength = 폴더내부의 이미지의 개수  
_assetCounter = 로드된 이미지의 개수  
  
## 함수  
### DataLoader(생성자)  
생성자는 String과 Function타입의 변수를 하나씩 받아옵니다.  
Stirng은 _libName, Function은 _completeFunc이 됩니다.  
또한 객체가 생성되면 _dataStack을 초기화 해주고 pushStack함수가 실행됩니다.  
  
### pushStack  
이미지를 차례로 로드하기 위한 함수입니다.  
인자로 넘겨받은 파일을 검사하여 폴더가 맞다면 해당 폴더내부로 들어가  
폴더내부의 이미지 숫자만큼 반복문을 실행하게 됩니다.  
반복문은 loader의 생성 및 load실행으로 이루어져있습니다.  
AssetManager의 enqueue함수를 참고하여 만들었습니다.  
  
### getName  
이미지의 URL주소를 넘겨받아 해당 이미지의 이름을 구하기위한 함수입니다.  
이미지 URL에서 앞부분의 _libName과 겹치는 부분을 제거해주어 이름을 구하게 됩니다.  
  
### onCompleteLoad  
pushStack함수에서 반복문 내부에서 생성된 loader가 load를 완료했을 경우 호출될 함수입니다.  
즉 이미지 하나를 로드하는데 성공할 때마다 호출이되며 이를 통해 _assetCounter를 증가시켜  
_assetCounter가 _assetLength이상이 되면 _completeFunc을 실행시켜줍니다.  
  
### uncaughtError  
pushStack함수에서 반복문 내부에서 생성된 loader가 load를 실패했을 경우 호출될 함수입니다.  
load가 실패된 경우는 해당 파일이 이미지파일이 아닌경우라 볼 수 있으며 이 경우 _assetCounter는 증가시켜주지만  
추가적인 행동은 하지 않습니다.  