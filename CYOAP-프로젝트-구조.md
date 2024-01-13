## CYOAP 폴더/Zip 프로젝트 구조
CYOAP 프로젝트 폴더나 Zip 파일을 열어보면 다음과 같은 파일, 폴더들이 보일겁니다.

![image](https://github.com/n7484443/cyoap_flutter/assets/7384324/a58044be-c287-4b2f-ad38-7753fc60f5e9)


* images - 이미지를 모아두는 폴더입니다
* nodes - 라인들과 라인들의 이름을 저장하는 폴더입니다.
  * ![image](https://github.com/n7484443/cyoap_flutter/assets/7384324/78f03496-d088-446d-bf4c-10821c46ca0a)
  * choicePage_n.json - ChoicePage n 번째의 파일을 나타냅니다. 현재는 사용되지 않지만, 추후 lineSetting 파일이 삭제되고 이 파일로 통합될 예정입니다.
  * lineSettings_n.json - ChoiceLine n 번째의 파일을 나타냅니다. 각 파일에는 ChoiceNode들과 배경 설정이 들어가 있습니다.
  * list.json - lineSettings_n 의 목록을 나타냅니다.

* imageSource.json - 이미지 출처를 모아두는 파일입니다.
* platform.json - 프로젝트의 설정들을 나타내는 파일입니다. 배경 색상, 프리셋, 변수 목록 등이 저장되어 있습니다.

