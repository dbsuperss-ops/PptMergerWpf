# PptMergerWpf

PowerPoint 파일을 병합하는 WPF 기반 도구입니다.

## 개요

PptMergerWpf는 여러 PowerPoint 파일을 하나의 파일로 병합하는 애플리케이션입니다.

## 기능

- 다중 PPTX 파일 병합
- 슬라이드 순서 조정
- 병합 결과 미리보기
- 사용자 친화적 인터페이스

## 요구사항

- .NET Framework 4.7.2 이상 또는 .NET 6+
- Windows 10 이상
- WPF 지원 환경
- Open XML SDK

## 설치 및 실행

```bash
# 소스 코드 빌드
dotnet build PptMergerWpf.csproj

# 실행
dotnet run
```

## 프로젝트 구조

```
PptMergerWpf/
├── App.xaml              # 애플리케이션 설정
├── MainWindow.xaml       # 메인 윈도우
├── PptMergerWpf.csproj   # 프로젝트 파일
├── bin/                  # 빌드 출력
├── obj/                  # 빌드 객체
└── README.md             # 이 파일
```

## 사용 방법

1. 애플리케이션 실행
2. 병합할 PPTX 파일 선택
3. 슬라이드 순서 조정
4. 병합 실행

## 라이선스

MIT License
