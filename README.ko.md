# ShinkaEvolve — 개요와 시작 안내

[English](https://github.com/remorser58/ShinkaEvolve/blob/main/README.en.md) · [日本語](https://github.com/remorser58/ShinkaEvolve/blob/main/README.ja.md) · [한국어](https://github.com/remorser58/ShinkaEvolve/blob/main/README.ko.md) · [简体中文](https://github.com/remorser58/ShinkaEvolve/blob/main/README.zh-CN.md)

ShinkaEvolve는 LLM이 제안하는 프로그램 변경, 진화 탐색과 평가기 피드백을 결합하여 과학 계산 코드의 개선 후보를 탐색하는 프레임워크입니다.

이 포크의 핵심을 정리한 안내이며 기존 README 전체 번역은 아닙니다.

이 저장소의 원본 프로젝트: [SakanaAI/ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve).

## 주요 기능

- 프로그램 집단과 평가한 해의 아카이브를 관리합니다.
- 로컬 또는 Slurm에서 후보를 평가하고 동시 작업 수를 설정합니다.
- CLI, Python 실행기와 WebUI로 탐색을 설정하고 결과를 확인합니다.

## 시작 방법

아래 명령은 원본 프로젝트의 PyPI 배포 패키지를 설치합니다. 탐색 실행 전에 docs/getting_started.md에 따라 제공자 인증 정보, 초기 프로그램과 평가기를 준비하세요.

```sh
pip install shinka-evolve
shinka_launch --help
```

## 요구사항과 지원 범위

Python 3.10 이상이 필요하며 패키지 메타데이터는 Alpha 상태로 분류합니다. 결과의 유용성은 검증기, 평가 지표, 모델과 계산 예산에 따라 달라집니다. 생성된 후보 자체가 정확성의 증명은 아닙니다.

## 자주 묻는 질문

### 어떤 과제에 적합한가요?

실행 가능한 초기 프로그램과 정확성 또는 의미 있는 목적함수를 측정할 평가기가 있는 과제에 적합합니다. examples와 core_concepts 문서에서 구조를 설명합니다.

### 설치 패키지명과 Python import 이름이 같나요?

배포 이름은 shinka-evolve이고 Python 모듈은 shinka입니다. 실행기는 ShinkaEvolveRunner입니다.

## 원문과 참고 문서

- [README.md](https://github.com/remorser58/ShinkaEvolve/blob/main/README.md)
- [docs/getting_started.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/getting_started.md)
- [docs/core_concepts.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/core_concepts.md)
- [docs/configuration.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/configuration.md)
- [LICENSE](https://github.com/remorser58/ShinkaEvolve/blob/main/LICENSE)

참고한 소스 기준: [a81940026ef8](https://github.com/remorser58/ShinkaEvolve/commit/a81940026ef841113676b081090318b26a6a89b5).
