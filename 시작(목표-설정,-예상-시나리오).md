# Sprite packer
목표 : 폴더내의 이미지들을 모두 불러온뒤 이를 하나의 이미지(Atlas)로 합쳐주기

## 시나리오?
1. 이미지들을 받아온다
2. 각 이미지들을 새로 만들어질 이미지에 적절하게 배치한다
3. 각 이미지들의 위치와 크기를 xml파일로 저장한다
4. 새로 만들어진 이미지를 다시 png파일로 변환후 저장한다

## 참고 사이트
패킹알고리즘
* http://gamedev.stackexchange.com/questions/2829/texture-packing-algorithm
* http://www.blackpawn.com/texts/lightmaps/default.html
* http://tibyte.kr/239

PNG파일생성
* http://stackoverflow.com/questions/9999734/how-to-save-bitmapdata-to-bitmap-bmp-file-or-much-faster-jpe-encoding-method