# OrderLab

주문 금액 계산 · CSV 매출 집계 · 주문 API를 pytest로 검증하고,
GitHub Actions로 자동 검사와 배포를 수행하는 실습 프로젝트.

배포된 보고서: https://ggony516.github.io/orderlab-project/

## 구성

| 모듈 | 기능 |
|---|---|
| `orderlab/pricing.py` | 소계 계산, 할인·배송비 적용 최종 금액 |
| `orderlab/csv_report.py` | CSV 주문 데이터 매출 집계 |
| `orderlab/api.py` | FastAPI 주문 생성·조회 |
| `generate_report.py` | 매출 HTML 보고서 생성 |

## 실행 방법

```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements-dev.txt
```

## 검사

```bash
ruff format .
ruff check .
python -m pytest -q
```

커버리지 포함:

```bash
python -m pytest --cov=orderlab --cov-report=term-missing
```

## 테스트 구성

| 파일 | 검증 내용 |
|---|---|
| `tests/test_pricing.py` | 정상·경계값(49,999 / 50,000 / 50,001)·예외, `parametrize` |
| `tests/test_csv_report.py` | 정상 집계, 빈 파일, 없는 파일, 숫자 변환 실패, `tmp_path` |
| `tests/test_api.py` | 201 생성 / 404 미존재 / 422 입력 오류, `TestClient` |
| `tests/conftest.py` | 공용 `sample_csv` fixture |

총 18개. 파일 테스트는 `tmp_path`를 써서 실제 데이터를 건드리지 않는다.

## CI/CD

`.github/workflows/ci-cd.yml`

| Job | 실행 조건 | 내용 |
|---|---|---|
| `quality` | push, pull_request | `ruff check` · `ruff format --check` · `pytest` |
| `deploy` | main push **그리고** quality 성공 | 보고서 생성 후 GitHub Pages 배포 |

배포 조건은 두 가지로 걸려 있다.

- `needs: quality` — 테스트가 실패하면 배포가 실행되지 않는다
- `if: github.event_name == 'push'` — PR에서는 검사만 하고 배포하지 않는다

## 겪은 실패와 해결

| 실패 | 원인 | 해결 |
|---|---|---|
| `ruff format --check` 실패 | 함수 사이 빈 줄 부족, 파일 끝 줄바꿈 누락 | commit 전에 `ruff format .` 실행 |
| `Deployment failed, try again later` | Pages 초기 설정이 잡히지 않음 | deploy job에 `actions/configure-pages@v5` 추가 |
| `No artifacts named "github-pages"` | GitHub API 일시 오류 | 재실행으로 해결 |

테스트를 의도적으로 실패시켜 push한 결과, `quality`는 실패하고 `deploy`는
실행되지 않는 것을 확인했다.