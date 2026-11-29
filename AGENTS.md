# AI CLI Auto Manager 에이전트 지침

- 작업 전에 [docs/decisions/README.md](docs/decisions/README.md)를 읽는다.
- [기여 지침](CONTRIBUTING.md)에 따라 실제 사용자 환경과 분리된 임시 환경에서 검사한다. 실행 중인 CLI와 사용자 기록을 보존한다.
- PR에 변경 범위, 검사 결과, 확인하지 못한 플랫폼을 적는다. 새 배포 파일은 `python3 scripts/check_manifest.py`로 검사한다.
- `main` 병합 시 CI가 실행된다. 태그 생성과 배포는 [릴리스 체크리스트](docs/release-checklist.md)에 따른 별도 수동 작업이다.
