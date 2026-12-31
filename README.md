# qa-pkg-nuget

NuGet 버전을 적는 방법별로 분석 결과가 맞는지 확인하는 시드입니다. 일부러 취약한 버전을 넣었으니 실제 서비스에 쓰지 마세요.

폴더마다 Newtonsoft.Json 버전이 달라서 결과만 보고 어느 폴더에서 나왔는지 알 수 있습니다.

| 폴더 | 확인하는 것 | Newtonsoft.Json 버전 |
| --- | --- | --- |
| csproj-attribute | `Version` 을 속성으로 적음 | 9.0.1 |
| csproj-element | `<Version>` 을 하위 요소로 적음 | 10.0.1 |
| csproj-variable | 같은 파일의 변수로 적음 | 10.0.2 |
| build-props | 변수가 Directory.Build.props 에 있음 | 10.0.3 |
| central-package | Directory.Packages.props 로 버전을 모아 관리, Lib 는 Dapper 만 2.0.123 으로 따로 지정 | 11.0.1 |
| packages-config | 옛 방식 packages.config | 11.0.2 |
| conditional | 대상 프레임워크마다 버전이 다름 | 12.0.1, 8.0.1 |
| lock-file | csproj 는 `12.*`, packages.lock.json 이 실제 버전 | 12.0.3 |
| assets-json | 복원 결과 obj/project.assets.json | 12.0.2 |
| fsproj | F# 프로젝트 | 8.0.3 |
| vbproj | VB 프로젝트 | 8.0.2 |
| slnx | 새 솔루션 형식 App.slnx | 6.0.8 |
| csproj-short | csproj 에 버전을 `2.3` 처럼 짧게 적음. 설치되는 것은 2.3.0 | 5.0.6 |
| central-short | Directory.Packages.props 에 버전을 짧게 적음. 설치되는 것은 2.3.0 | 5.0.5 |
| no-solution | 솔루션 파일이 없음 | 7.0.1 |
| paket-lock | Paket. paket.dependencies 는 범위, paket.lock 이 실제 버전 | 6.0.5 |
| paket-nolock | Paket. paket.lock 없이 paket.dependencies 만 | 6.0.6 |
| paket-lock-zero | Paket. 끝자리가 0 인 버전만 모음. paket.lock 에는 `2.3` 처럼 줄여 적힘 | 5.0.8 |
| paket-nolock-zero | 위와 같은 버전을 paket.dependencies 에 `2.3.0` 으로 다 적음(비교용) | 5.0.7 |

나머지 폴더에는 모두 App.sln 이 있습니다. 하위 패키지(System.Text.Encodings.Web 4.5.0 등)는 파일에 적혀 있는 packages-config, lock-file, assets-json 에서만 정답에 넣었습니다. 나머지는 파일에 적힌 것만 읽는 방식이라 직접 쓴 패키지만 정답입니다. central-package 의 log4net 은 목록에만 있고 쓰지 않는 패키지입니다. Paket 은 paket.lock 에 끝자리 0 을 빼고 적습니다(2.1.0 → 2.1). 실제로 설치되는 것은 2.1.0 이라 정답은 2.1.0 이고, tools/check.py 는 2.1 과 2.1.0 을 같은 버전으로 봅니다.

paket-lock-zero, csproj-short, central-short 의 BouncyCastle.Cryptography 2.3.0, System.Text.Encodings.Web 5.0.0, System.IO.Pipelines 4.5.0 은 다음 패치 버전에서 취약점이 고쳐졌습니다. Snappier 1.1.0 은 CVE-2023-28638 만 1.1.1 에서 고쳐졌습니다. 버전이 하나라도 올라가면 취약점이 빠집니다.

전체 정답은 `expected.json` 에 있습니다.

    python3 tools/check.py <스캔 결과 zip 또는 libraryOutput.json> [--no-dev]
