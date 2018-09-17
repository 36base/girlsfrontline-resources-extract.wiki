# AssetBundle 파일 가져오기

## AssetBundle이 무엇인가

유니티에서 사용하는 에셋(즉 리소스)들을 묶어놓은 파일을 말합니다. 소녀전선에서는 `*.ab` 확장자를 사용합니다.

## 기기에서 PC로 가져오기

Android 4.4 (KitKat) 을 사용하는 NoxPlayer 기준이므로 사용하시는 환경에 따라 차이가 있을 수 있습니다. PC에서 작업을 해야하기 때문에 가능하면 안드로이드 에뮬레이터를 사용하는 것을 추천합니다.

1. 소녀전선의 모든 데이터를 다운로드 한 후 아래 경로에 `ES 파일 탐색기`를 이용해 가줍니다.
    - 중국 운영사 서버
        > (내부 저장소)/Android/data/com.digitalsky.girlsfrontline.cn/files/Android/*.ab

    - 중국 비리비리 서버
        > (내부 저장소)/Android/data/com.digitalsky.girlsfrontline.cn.bili/files/Android/*.ab

    - ~~한국 서버 **(루트 권한 필요)**~~
        > ~~/data/data/kr.twxy.and.snqx/files/Android/*.ab~~ 변경되었습니다.

    - 중국 비리비리 서버
        > (내부 저장소)/Android/data/kr.twxy.and.snqx/files/Android/*.ab
2. 파일을 PC로 붙여넣습니다. NoxPlayer의 경우 `/mnt/shared/Other` 에 붙여넣고, PC의 `Nox_share`폴더에서 찾으면 됩니다.

## AssetBundle 파일 분류
- 공지사항
    * 리소스의 종류별로 AssetBundle(*.ab)파일이 분류되어 있습니다. 리소스 추출을 할 때 유용하게 사용하기 위해 작성합니다. 글자 순서대로 작성되어있습니다.

    * 누락되거나 설명이 잘못된 파일이 있을 수 있습니다. 제보는 언제나 환영합니다.

    * 클라이언트 버전 **2.012** 업데이트 이후로 기존 오디오 관련 AssetBundle이 사라지고 `.acb.bytes`형식으로 바뀌었습니다.

- `asset_textes.ab`
    - 게임에서 사용되는 거의 모든 텍스트가 들어있습니다.

- `charactor_(이름).ab`
    - 전술인형, 철혈 및 정규군, NPC 등의 일러스트와 SD 이미지와 데이터 등이 있습니다.
    - 리소스의 종류에 따라서 이름 뒤에 부가설명이 붙기도 합니다. 업데이트 이후로 spine2d 데이터와 일러스트가 분리되어있는 경우가 생겼습니다.

        부가설명 | 설명
        --------|----
        _(번호) | 스킨 번호
        _he | 검열됨
        _spine | spine2d (인형 SD) 데이터
        ~~_jpvoice~~ | ~~일본어 음성 데이터~~

- `live2d_(이름).ab`
    - 전술인형, 전술요정, 배경의 Live2D 데이터가 저장되어있습니다.
    - 이미지를 제외한 데이터 파일들에는 암호화가 되어있는 것으로 추정됩니다.

- `resource_avgtexture(숫자).ab`
    - 게임 스토리에서 주로 사용되는 CG/BG 이미지가 들어있습니다.

- `resource_cardavatar.ab`
    - ID카드에서 사용되는 아이콘들의 이미지가 들어있습니다.

- `resource_cardhomebg.ab`
    - 기지 배경 이미지가 들어있습니다.

- `resource_fairy.ab`
    - 전술요정의 이미지가 들어있습니다. (일반/SD)

- `resource_icon_(이름).ab`
    - 게임에서 사용되는 아이콘들이 들어있습니다.

        이름 | 설명
        -----|----
        achievementicon | 업적 아이콘
        emoji | 전술인형 숙소 SD 말풍선
        enemy | 적(철혈, 정규군 등) 아이콘
        **equip** | **장비**
        furniture_(이름) | 숙소 가구 아이콘
        gift | 선물(막대사탕, 케잌, 스킨 등)
        item | 도구, 자원, 상점 판매물품 아이콘
        logo | 그리폰, 철혈, 정규군 로고
        medalflagbg | 훈장 배경 깃발
        medalicon | 훈장 아이콘
        mission | 일반 전역 미션 이미지
        ops | 이벤트 전역 미션 이미지

- `resource_notebook.ab`
    - 카페 기록장에 사용되는 리소스가 들어있습니다.

- `resource_title.ab`
    - 전역 상단 타이틀에 사용되는 배경, 글자 이미지가 들어있습니다.

- `resource_(이름)_furniture.ab`
    - 가구 리소스가 들어있습니다.

- `sprites_(이름).ab`
    - 소녀전선에서 사용되는 스프라이트들이 들어있습니다.

        이름 | 설명
        --- | ---
        activemap | 일반 전역 리소스(배경, 스프라이트, 버튼 등등)
        activityops | 이벤트 전역 리소스(특이점, 딥다이브 등등)
        battlebackground.ab | 전투중에 나오는 배경 이미지
        cardbg | ID카드 배경 이미지
        dorm | ~~??~~
        effect | ~~총구 화염 이펙트로 추정~~
        notebook | 카페 기록장 리소스
        ui | UI 리소스(버튼, 스킬아이콘 등등)

- `(이름).acb.bytes`
    - 원래 bgm이나 일본어 음성 AssetBundle에 있던 파일이 2.012 업데이트 후 밖으로 나오게 되었습니다. `*.acb.bytes` 파일도 추출기 2.0 이상에서는 wav로의 해독을 지원합니다.