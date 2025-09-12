# 🎹 감정 기반 음악 생성 서비스 – 기술 문서 Wiki

본 Wiki는 이미지 기반 감정 분석을 통한 음악 생성 서비스의 **기술적 의사결정**, **시스템 아키텍처**, **성능 최적화** 과정을 체계적으로 문서화한 공간입니다.  

프로젝트 참여자와 기여자들은 본 문서를 통해 기술 선택 배경과 실험 결과를 공유하고, 향후 개발 방향성을 논의할 수 있습니다.

---

## 시스템 아키텍처 개요
<img alt="image" src="https://github.com/user-attachments/assets/13898e54-ed99-4ddb-83f8-0395de5a43f0" />

---

## 기술 문서 목록

### **1. 기술 선택 보고서**  
[📄 기술 선택 보고서.pdf](https://github.com/4CO4CO/4co4co-backend/raw/develop/docs/기술_선택_보고서.pdf)  
이미지 기반 감정 음악 생성 서비스에 적합한 기술 스택을 선정한 문서입니다.  
- **Python + FastAPI** 선택 이유: PyTorch 기반 AI 연동, 비동기 I/O 최적화, SSE 구현 용이  
- 성능 목표: 평균 응답 1초, 10 TPS 이상, 동시 30~100명 처리  
- Uvicorn 튜닝 결과: `workers=3~4`, `uvloop`, `httptools` 조합에서 목표 성능 달성  

---

### **2. 비동기 처리 방식 설계 및 실험**  
[📄 비동기 처리 방식의 선택과 실험.pdf](https://github.com/4CO4CO/4co4co-backend/raw/develop/docs/비동기_처리_방식의_선택과_실험.pdf)  
AI 음악 생성의 긴 처리 시간을 효율적으로 다루기 위해 비동기 구조를 실험·비교한 문서입니다.  
- Thread: 안정적이지만 지연·확장성 한계  
- Polling: 응답은 빠르나 큐 적체 문제  
- Celery: 즉시 응답 + 병렬 처리 안정성 확보  
➡ 운영 단계에서는 **Celery + RabbitMQ** 조합이 최적  

---

### **3. SSE 실시간 통신 설계**  
[📄 SSE(Server-Sent Events) 선택 배경 및 의사결정 과정.pdf](https://github.com/4CO4CO/4co4co-backend/raw/develop/docs/SSE(Server-Sent_Events)_선택_배경_및_의사결정_과정.pdf)  
실시간 음악 생성 상태를 사용자에게 전달하기 위해 통신 방식을 검토한 문서입니다.  
- WebSocket: 과도한 양방향 구조 → 불필요  
- Polling: 간단하지만 지연·트래픽 증가 문제  
- SSE: 단방향 푸시에 최적, 자동 재연결·저비용 구조  
- 구현 포인트: 이벤트 ID로 유실 방지, `ping=15s` keep-alive, CORS/Nginx 설정  

---

### **4. MongoDB 데이터 모델링 및 최적화**  
[📄 MongoDB 사용 및 컬렉션 설계 배경 정리.pdf](https://github.com/4CO4CO/4co4co-backend/raw/develop/docs/MongoDB_사용_및_컬렉션_설계_배경_정리.pdf)  
풍등 단위 데이터 구조와 조회 중심 서비스 특성에 맞춰 MongoDB를 채택한 배경과 최적화 전략을 정리한 문서입니다.  
- 풍등 단위 단일 컬렉션(`lanterns`) 설계로 일관성·조회 효율 확보  
- `lantern_id` 인덱싱을 통한 조회 성능 안정화 (최악 응답 시간 10배 개선)  
- 이미지·음악·태스크 상태를 한 문서에 통합 저장 → 간결한 CRUD 처리  

---

### **5. AI 서빙 전략 및 최적화**  
[📄 최종적인 백엔드 서빙 전략.pdf](https://github.com/4CO4CO/4co4co-backend/raw/develop/docs/최종적인_백엔드_서빙_전략.pdf)  
AI 감정 분석 + 음악 생성 모델을 효율적으로 서빙하기 위한 전략을 정리한 문서입니다.  
- 배포 환경: AWS g4dn(T4 16GB) vs RTX 4060(8GB) 비교  
- 설계: **이미지 단위 Task (CPU→GPU 순차 실행)**  
- 구조: CPU는 병렬 처리, GPU는 세마포어 기반 직렬 처리  
- 결론: **Hybrid 전략 (CPU=감정 추출, GPU=MusicGen)**이 VRAM·성능 균형에 최적  

---

### **6. 트러블슈팅 가이드**  
[📄 팀장님 질문 - WHY SSE는 ping을 날리는데 HTTP API와 다른 것인가.pdf](https://github.com/4CO4CO/4co4co-backend/raw/develop/docs/팀장님_질문_WHY_SSE는_ping을_날리는데_HTTP_API_요청하는_것과_뭐가_다른_것인가.pdf)  
SSE 통신 방식에 대한 내부 질의와 안정성 검증 내용을 정리한 문서입니다.  
- Polling: 매번 핸드셰이크 → 오버헤드와 지연 발생  
- SSE: 연결 1회 후 단방향 스트리밍, ping은 단순 keep-alive  
- WebSocket 대비 단순하고 가벼운 구조  
- 안정성 포인트: 이벤트 순서 보장, 자동 재연결, 50명 동시 연결 실험  
