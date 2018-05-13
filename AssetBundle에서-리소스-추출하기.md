# AssetBundle애서 리소스 추출하기

## 시작하기

AssetBundle에서 리소스를 추출하는 프로그램은 여러가지가 있지만 우리는 [AssetStudio](https://github.com/Perfare/AssetStudio)를 사용할 예정입니다. 기존에는 UABE를 많이 사용했는데, 얼마전에 AssetStudio가 가지고 있던 단점이 해결되어서 이걸 쓰는게 더 낫습니다.

먼저 [이 링크](https://ci.appveyor.com/project/Perfare/assetstudio/branch/master/artifacts)에 가서 자신의 운영체제에 맞는 앱을 받습니다. 그 후 적당한 곳에 압축을 풀어주세요.

![2-1](https://raw.githubusercontent.com/wiki/36base/girlsfrontline-resources-extract/image/2/1.png)

압축을 풀면 이런 파일들이 나타납니다. 맨 위에 있는 AssetStudio를 실행해줍니다.

![2-2](https://raw.githubusercontent.com/wiki/36base/girlsfrontline-resources-extract/image/2/2.png)

프로그램을 시작하면 이런 화면이 나타납니다. 오른쪽에 있는 `File-Load file`을 눌러주세요.

![2-3](https://raw.githubusercontent.com/wiki/36base/girlsfrontline-resources-extract/image/2/3.png)

여기서 본인이 필요한 AssetBundle 파일을 찾아서 선택하시면 됩니다. 
> 참조 : [AssetBundle 파일 분류](/AssetBundle-파일-가져오기#assetbundle-파일-분류)

![2-4](https://raw.githubusercontent.com/wiki/36base/girlsfrontline-resources-extract/image/2/4.png)

추출하고 싶은 리소스들을 선택한 후 `Export-Selected assets`를 누르고 파일이 추출될 폴더를 선택합니다.

![2-5](https://raw.githubusercontent.com/wiki/36base/girlsfrontline-resources-extract/image/2/5.png)

양이 많은 경우 시간이 상당히 걸립니다. 좌하단에 로딩바가 나옵니다.

## 알아두면 좋은 내용
![2-6](https://raw.githubusercontent.com/wiki/36base/girlsfrontline-resources-extract/image/2/6.png)
- `Show Type` 메뉴에서 보고싶은 종류의 리소스만 골라서 볼 수 있습니다.

    이름 | 설명
    ---|---
    TextAsset | 텍스트/바이너리 파일. acb도 여기 속합니다.
    Texture2D | 이미지
    Sprite | 스프라이트. 스프라이트별로 잘려진 UI 리소스 추출이 가능
    기타 등등 | 이정도만 알아도 소전에 들어가는건 다 추출가능

![2-7](https://raw.githubusercontent.com/wiki/36base/girlsfrontline-resources-extract/image/2/7.png)
- 옵션이 여러가지 있습니다.

    옵션 이름|설명
    ---|---
    Display all assets | 필요 없는 asset들도 보여줍니다. 필요 없습니다.
    Display asset original name | asset의 원본 이름(경로 포함)으로 뜹니다. 추출할때도 이름에 포함되어있는 경로가 포함되어 있는 채로 나옵니다.
    Enable preview | 미리보기입니다. 끌 이유가 없습니다.
    Display asset information | 미리보기창 좌상단에 asset의 정보를 보여줍니다. 켜둬도 상관 없습니다.
    Open file/folder after export | 추출이 끝나고  폴더/파일을 열지 여부입니다.
    Group exported assets by type/source file | 추출할 asset들을 type(Texture2d/a.png) 으로 묶을지 AssetBundle로 묶을지 결정합니다. 후자의 경우 CAB-??? 형식의 알수없는 폴더에 들어가기 되니 선택하지 않는것을 추천합니다.
    Do not group exported assets | 바로 위 옵션의 추가옵션입니다. 아예 선택한 폴더에 전부 섞어넣습니다.
    Export options | 여러가지 3D 모델용 설정이 있습니다. 소녀전선 리소스를 추출하는 우리는 건드리지 않아도 좋습니다.