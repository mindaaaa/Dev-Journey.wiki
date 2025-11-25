
> [!IMPORTANT]
> 📌 이 문서에 적힌 변경 파일 범위는 ‘예상치’이며 참고용입니다!<br>
> 
> 공식 명세가 아니므로 그대로 따르지 말고, 구현 시 자의적인 해석이 반드시 잇따라야 합니다.<br>
> 구현 단계에서 발생하는 추가 수정 사항은
태스크 담당자의 판단과 책임으로 진행됩니다.<br>
> 작업 범위 파악 후에는 문서를 다시 확인하지 않고,
각자 필요한 파일을 스스로 찾아가며 작성하는 것을 권장합니다!


## 리팩토링 Story Backlog

### 평가 기준

- **P0 (필수)**: 핵심 기능 미동작, 배포 블로커
- **P1 (높음)**: 사용자 경험/안정성에 직접 영향
- **P2 (중간)**: 개선 사항, 시간 여유 있을 때
- **P3 (낮음)**: 장기 개선, 리팩토링 범위 밖

---

### Story 1 — 웹소켓 merge conflict 해결 및 연결 안정화

**우선순위**: P0 (필수)  
**예상 시간**: 0.5-1일  
**영향도**: ⭐⭐⭐⭐⭐ (블로커)

[Frontend Tasks]

| Task ID | Task Description                                    | Acceptance Criteria                                                                 | 예상 변경 범위                                                                 |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| S1-FE1  | feat-#95 브랜치와 main 브랜치 conflict 확인 및 해결 | - 웹소켓 연결 관련 코드 충돌 해결<br>- 연결 로직 정상 동작 확인                      | `frontend/src/hooks/useSocket.ts` - conflict 해결, 연결 로직 검증              |
| S1-FE2  | 웹소켓 연결 실패 시 에러 처리 개선                  | - 연결 실패 시 사용자에게 명확한 메시지 표시<br>- 재연결 로직 검증                   | `frontend/src/hooks/useSocket.ts` - 에러 핸들링 강화, 재연결 로직 확인         |
| S1-FE3  | 웹소켓 연결 상태 UI 표시                            | - 연결 중/연결됨/에러 상태를 UI에 표시<br>- 사용자가 연결 상태를 확인할 수 있음     | `frontend/src/components/` - 연결 상태 표시 컴포넌트 추가 (선택적)            |

[Backend Tasks]

| Task ID | Task Description                                    | Acceptance Criteria                                                                 | 예상 변경 범위                                                                 |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| S1-BE1  | feat-#95 브랜치와 main 브랜치 conflict 확인 및 해결 | - 웹소켓 게이트웨이 관련 코드 충돌 해결<br>- 세션 미들웨어 통합 확인                  | `backend/src/websocket/` - conflict 해결<br>`backend/src/middlewares/` - 세션 처리 확인 |
| S1-BE2  | 웹소켓 연결 시 세션 검증 로직 강화                  | - 세션 없이 연결 시도 시 명확한 에러 반환<br>- 중복 연결 방지 로직 검증             | `backend/src/websocket/websocket.gateway.ts` - 세션 검증 로직 확인             |
| S1-BE3  | 웹소켓 어댑터 및 미들웨어 통합 테스트               | - 세션 미들웨어가 웹소켓 연결에 정상 적용되는지 확인<br>- CORS 설정 확인            | `backend/src/websocket/websocket.adapter.ts` - 미들웨어 통합 확인             |

**예상 변경 파일**
- `frontend/src/hooks/useSocket.ts` - conflict 해결, 연결 로직 수정
- `backend/src/websocket/websocket.gateway.ts` - conflict 해결, 세션 검증 강화
- `backend/src/websocket/websocket.adapter.ts` - 미들웨어 통합 확인
- `backend/src/middlewares/os-session.middleware.ts` - 웹소켓 세션 처리 확인

**예상 이유**
- feat-#95 브랜치에서 웹소켓 기능 추가/수정 시 main 브랜치와 충돌 발생?
- 세션 미들웨어와 웹소켓 어댑터 통합 과정에서 타입/로직 불일치 가능성?
- 배포 환경에서 웹소켓 연결 실패 시 명확한 에러 처리 필요

---

### Story 2 — 배포 서버 파일 시스템 명령어 동작 안 함 해결

**우선순위**: P0 (필수)  
**예상 시간**: 1-2일  
**영향도**: ⭐⭐⭐⭐⭐ (핵심 기능)

[Frontend Tasks]

| Task ID | Task Description                                    | Acceptance Criteria                                                                 | 예상 변경 범위                                                                 |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| S2-FE1  | 파일 시스템 명령어 실행 시 에러 처리 개선           | - 배포 환경에서 명령 실패 시 명확한 에러 메시지 표시<br>- 경로 관련 에러 구분       | `frontend/src/components/terminal/commandHandler.ts` - 에러 메시지 개선        |
| S2-FE2  | 터미널에서 경로 표시 정확성 확인                    | - pwd 명령어 결과가 정확히 표시되는지 확인<br>- 상대/절대 경로 표시 정확성          | `frontend/src/components/terminal/Terminal.tsx` - 경로 표시 로직 확인 (선택적) |

[Backend Tasks]

| Task ID | Task Description                                    | Acceptance Criteria                                                                 | 예상 변경 범위                                                                 |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| S2-BE1  | process.cwd() 대신 절대 경로 사용하도록 변경         | - 환경 변수 `STORAGE_PATH` 도입<br>- 모든 경로 해석을 절대 경로 기반으로 변경        | `backend/src/file/file.service.ts` - storagePath를 환경 변수 기반으로 변경<br>`backend/src/session/session.service.ts` - storagePath 수정<br>`backend/src/space/space.service.ts` - storagePath 수정 |
| S2-BE2  | 배포 환경 경로 설정 검증 로직 추가                   | - 환경 변수가 없을 때 명확한 에러 반환<br>- 경로 존재 여부 검증                     | `backend/src/file/file.service.ts` - 초기화 시 경로 검증 로직 추가            |
| S2-BE3  | 파일 시스템 명령어 경로 해석 로직 개선              | - 상대 경로를 절대 경로로 변환하는 로직 검증<br>- 배포 환경에서 경로 해석 정확성 확인 | `backend/src/file/file.service.ts` - `resolvePath()`, `convertToPhysicalPath()` 메서드 검증 |
| S2-BE4  | docker-sandbox 서비스 경로 처리 확인                 | - Docker 컨테이너 내부 경로 처리 확인<br>- process.cwd() 사용 부분 수정              | `backend/src/docker-sandbox/docker-sandbox.service.ts` - 경로 처리 로직 수정  |

**예상 변경 파일**
- `backend/src/file/file.service.ts` - `storagePath`를 환경 변수 기반으로 변경, 경로 해석 로직 검증
- `backend/src/session/session.service.ts` - `storagePath`, `tableStoragePath` 환경 변수 기반으로 변경
- `backend/src/space/space.service.ts` - `storagePath` 환경 변수 기반으로 변경
- `backend/src/docker-sandbox/docker-sandbox.service.ts` - `backendPath` 환경 변수 기반으로 변경
- `backend/src/main.ts` - `sessionPath` 환경 변수 기반으로 변경 (선택적)
- 환경 변수 설정 파일 (`.env`, `docker-compose.yml`) - `STORAGE_PATH` 추가

**예상 이유**
- 배포 환경에서 `process.cwd()`가 예상과 다른 디렉토리를 가리킬 수 있음 (Docker 컨테이너, PM2 등)
- 상대 경로 기반 파일 접근이 배포 환경에서 실패할 가능성 높음
- 환경 변수로 경로를 명시적으로 지정하면 배포 환경별 설정이 용이함

---

### Story 3 — 클라이언트 윈도우 동작 서버 동기화

**우선순위**: P1 (높음)  
**예상 시간**: 1-2일  
**영향도**: ⭐⭐⭐⭐ (데이터 일관성)

[Frontend Tasks]

| Task ID | Task Description                                    | Acceptance Criteria                                                                 | 예상 변경 범위                                                                 |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| S3-FE1  | 윈도우 드래그 이벤트에 API 호출 추가                | - 드래그 종료 시 `/api/windows/move` 호출<br>- 서버에 윈도우 위치 업데이트           | `frontend/src/components/desktop/DockBottom.tsx` - `onHeaderDragStart` 내부 `onUp` 핸들러에 API 호출 추가 |
| S3-FE2  | 포커스 변경 시 서버 업데이트                        | - 윈도우 클릭/포커스 시 zIndex 서버 동기화<br>- isActive 상태 서버 반영             | `frontend/src/components/desktop/DockBottom.tsx` - 포커스 핸들러에 API 호출 추가<br>`frontend/src/components/shared/Window.tsx` - 포커스 이벤트 처리 (확인 필요) |
| S3-FE3  | Debounce 적용으로 성능 최적화                       | - 드래그 중 과도한 API 호출 방지<br>- 드래그 종료 후 한 번만 호출되도록 최적화      | `frontend/src/components/desktop/DockBottom.tsx` - debounce 유틸리티 적용     |
| S3-FE4  | 서버 동기화 실패 시 에러 처리                       | - API 호출 실패 시 사용자에게 알림<br>- 로컬 상태와 서버 상태 불일치 처리             | `frontend/src/components/desktop/DockBottom.tsx` - 에러 핸들링 추가           |

[Backend Tasks]

| Task ID | Task Description                                    | Acceptance Criteria                                                                 | 예상 변경 범위                                                                 |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| S3-BE1  | 윈도우 이동 API 응답 검증                           | - `/api/windows/move` 엔드포인트가 정상 동작하는지 확인<br>- zIndex 업데이트 로직 확인 | `backend/src/window/window.service.ts` - `moveWindow()` 메서드 검증 (이미 구현되어 있을 가능성 높음) |
| S3-BE2  | 포커스 변경 API 추가 (필요 시)                      | - 윈도우 포커스 변경을 위한 엔드포인트 추가<br>- zIndex 및 isActive 업데이트        | `backend/src/window/window.controller.ts` - 포커스 변경 엔드포인트 추가 (필요 시)<br>`backend/src/window/window.service.ts` - 포커스 변경 로직 추가 |
| S3-BE3  | 웹소켓을 통한 윈도우 상태 브로드캐스트 (선택적)     | - 윈도우 이동 시 다른 클라이언트에 실시간 알림<br>- 멀티 유저 환경 대비             | `backend/src/websocket/websocket.gateway.ts` - 윈도우 이벤트 브로드캐스트 (선택적) |

**예상 변경 파일**
- `frontend/src/components/desktop/DockBottom.tsx` - 드래그 종료 시 `moveWindow()` API 호출 추가, debounce 적용
- `frontend/src/components/shared/Window.tsx` - 포커스 이벤트 처리 확인 및 API 호출 추가 (필요 시)
- `frontend/src/api/window/windowsApi.ts` - 포커스 변경 API 함수 추가 (필요 시)
- `backend/src/window/window.controller.ts` - 포커스 변경 엔드포인트 추가 (필요 시)
- `backend/src/window/window.service.ts` - 포커스 변경 로직 추가 (필요 시)

**예상 이유**
- 현재 클라이언트에서만 윈도우 위치/상태를 관리하여 서버와 불일치 발생 가능
- 페이지 새로고침 시 서버 상태와 클라이언트 상태가 달라질 수 있음
- 멀티 탭 환경에서 윈도우 상태가 동기화되지 않을 수 있음

---

### Story 4 — 세션 관리 시스템 불일치 해결

**우선순위**: P1 (높음)  
**예상 시간**: 1-2일  
**영향도**: ⭐⭐⭐ (데이터 일관성)

[Frontend Tasks]

| Task ID | Task Description                                    | Acceptance Criteria                                                                 | 예상 변경 범위                                                                 |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| S4-FE1  | 세션 관련 API 호출 일관성 확인                      | - SpaceId 기반 API 호출이 일관되게 이루어지는지 확인<br>- 세션 ID 전달 방식 확인   | `frontend/src/api/` - 세션 관련 API 호출 코드 검토 (대부분 자동 처리될 가능성) |

[Backend Tasks]

| Task ID | Task Description                                    | Acceptance Criteria                                                                 | 예상 변경 범위                                                                 |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| S4-BE1  | SpaceId 기반으로 통일되지 않은 서비스 찾기          | - SessionService와 SpaceService 간 불일치 확인<br>- SpaceId 사용이 일관되는지 검증  | `backend/src/session/session.service.ts` - SpaceId 처리 로직 확인<br>`backend/src/space/space.service.ts` - SpaceId 사용 일관성 확인 |
| S4-BE2  | 세션 테이블과 Space 매핑 로직 검증                  | - session-table.json과 Space 데이터 일관성 확인<br>- 세션 생성 시 Space 생성 로직 검증 | `backend/src/session/session.service.ts` - `createSessionTable()`, `getSpaceId()` 메서드 검증<br>`backend/src/middlewares/os-session.middleware.ts` - 세션-Space 매핑 로직 확인 |
| S4-BE3  | 세션 부팅 로직 일관성 확인                          | - SystemService의 boot 로직이 SessionService와 일관되는지 확인<br>- Space 생성/복원 로직 검증 | `backend/src/system/system.service.ts` - `boot()` 메서드 검증<br>`backend/src/session/session.service.ts` - 세션 생성 로직과 비교 |
| S4-BE4  | 테스트 코드 업데이트                                 | - 변경된 로직에 맞게 테스트 코드 수정<br>- 세션-Space 매핑 테스트 추가             | `backend/src/session/session.service.spec.ts` - 테스트 업데이트<br>`backend/src/space/space.service.spec.ts` - 테스트 추가 (필요 시) |

**예상 변경 파일**
- `backend/src/session/session.service.ts` - SpaceId 처리 로직 일관성 확인 및 수정
- `backend/src/space/space.service.ts` - SpaceId 사용 일관성 확인
- `backend/src/system/system.service.ts` - boot 로직 일관성 확인
- `backend/src/middlewares/os-session.middleware.ts` - 세션-Space 매핑 로직 검증
- `backend/src/session/session.service.spec.ts` - 테스트 코드 업데이트

**예상 이유**:
- 설계 변경으로 인해 SessionService와 SpaceService 간 불일치 발생 가능
- 세션 생성 시 Space 생성 로직이 여러 곳에 분산되어 일관성 문제 가능
- SpaceId 기반으로 통일하는 과정에서 일부 서비스가 누락되었을 가능성

---

### Story 5 — CI 개선

**우선순위**: P2 (중간)  
**예상 시간**: 0.5-1일  
**영향도**: ⭐⭐⭐ (품질 보장)

[Frontend Tasks]

| Task ID | Task Description                                    | Acceptance Criteria                                                                 | 예상 변경 범위                                                                 |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| S5-FE1  | 프론트엔드 테스트 실행 확인                         | - GitHub Actions에서 프론트엔드 테스트가 실행되는지 확인<br>- 테스트 실패 시 CI 실패 | `.github/workflows/` - 프론트엔드 테스트 단계 추가 (필요 시)                  |

[Backend Tasks]

| Task ID | Task Description                                    | Acceptance Criteria                                                                 | 예상 변경 범위                                                                 |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| S5-BE1  | GitHub Actions에 테스트 실행 추가                   | - 백엔드 테스트가 CI에서 자동 실행되도록 설정<br>- 테스트 실패 시 CI 실패           | `.github/workflows/` - 백엔드 테스트 실행 단계 추가                            |
| S5-BE2  | E2E 테스트 설정 확인                                 | - E2E 테스트가 정상 실행되는지 확인<br>- Docker 환경에서 테스트 실행 가능 여부 확인  | `backend/test/` - E2E 테스트 설정 확인<br>`docker-compose.yml` - 테스트 환경 설정 확인 |
| S5-BE3  | 코드 커버리지 리포트 추가 (선택적)                  | - 테스트 커버리지 리포트 생성<br>- PR에 커버리지 정보 표시                          | `.github/workflows/` - 커버리지 리포트 생성 단계 추가 (선택적)                |

**예상 변경 파일**
- `.github/workflows/` - CI 워크플로우 파일 수정/추가
- `backend/test/` - E2E 테스트 설정 확인
- `docker-compose.yml` - 테스트 환경 설정 확인 (필요 시)

**예상 이유**
- 현재 CI에 테스트 실행이 없어 코드 품질 보장이 어려움
- 자동화된 테스트로 리팩토링 안정성 향상
- PR 단계에서 테스트 실패를 조기에 발견 가능

---

## 1주 리팩토링 계획 (제안)

**주차별 목표**

| 요일  | 작업                                | 예상 시간 |
| ----- | ----------------------------------- | --------- |
| 월-화 | P0 작업 완료 (웹소켓 & 파일 시스템) | 2일       |
| 수-목 | P1 작업 진행 (동기화 & 세션 시스템) | 2일       |

> P2는 어... 안해도 ........ 

**최소 목표**: P0 완료 (핵심 기능 동작 확보)
**최선 목표**: P0 & P1 완료 (안정성 확보)

---

## 결정 필요 사항

1. **웹소켓 (#1)**: feat-#95 브랜치 상태 확인 → conflict 해결 가능 여부 판단
2. **파일 시스템 (#2)**: 배포 환경 경로 설정 확인 → 환경 변수 도입 여부
3. **동기화 (#8)**: 실시간 업데이트 vs 배치 업데이트 선택
4. **세션 시스템 (#6)**: SpaceId 기반 통일 범위 확인 → 영향받는 서비스 파악

---

## 참고사항

- 시간 부족 시 P0만 집중하여 핵심 기능 확보를 우선
- 각 작업은 독립적으로 진행 가능할 것 같음
