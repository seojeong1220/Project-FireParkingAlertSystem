# 지하식 소화전 불법주차 방지 음성 안내 시스템

## 프로젝트 소개
지하식 소화전은 외부에서 인지하기 어려운 구조로 인해 불법 주·정차가 빈번하게 발생하며,
화재 발생 시 소방차의 소화전 접근을 지연시키는 문제를 가지고 있습니다.

본 프로젝트는 **로드셀(무게 감지 센서)** 과 **금속 감지 센서**를 결합하여
차량 또는 사람이 지하식 소화전 위에 올라왔을 경우 이를 자동으로 감지하고, 
**음성 안내 및 LED 경고를 통해 즉각적인 주정차 방지**가 이루어지도록 설계한
IoT 기반 공공 안전 시스템입니다.

또한, 태양광 기반 전원 시스템을 적용하여 외부 전원 없이도 지속적인 운영이 가능하도록 구현했습니다.
<img width="873" height="424" alt="image" src="https://github.com/user-attachments/assets/f1e4fbf7-60ee-40c3-bca6-d9ba4639ec09" />
<img width="808" height="470" alt="image" src="https://github.com/user-attachments/assets/d60efc27-165b-40d4-9db1-2524f91b4230" />
<img width="857" height="503" alt="image" src="https://github.com/user-attachments/assets/a816d2f2-4b66-4c76-b467-06d28cd38c5a" />


## 사용 기술
- Arduino UNO
- Load Cell + HX711
- Metal Detection Sensor
- Mini MP3 Player Module
- Solar Panel
- TP4056 Li-ion Charger
- LM2596 DC-DC Converter
- IP67 Speaker
- LED / Light Sensor

## 주요 기능
- 로드셀 기반 무게 감지를 통한 보행자·차량 인식
- 금속 감지 센서를 이용한 차량 여부 판별
- 불법 주정차 감지 시 음성 안내 자동 재생
- LED 점등을 통한 시각적 경고 제공
- 조도 센서 기반 야간 자동 LED 동작
- 태양광 충전 기반 저전력 무전원 시스템

## 시스템 동작 로직



https://github.com/user-attachments/assets/788977ed-b2d6-4016-b2af-9d9c502a21d3


1. 로드셀에서 일정 무게 이상 감지
2. 금속 감지 센서를 통해 차량 여부 확인
3. 조건 만족 시 음성 안내 출력 및 LED 점등
4. 중복 동작 방지를 위한 상태 플래그 제어

## 설계 포인트
- Solar Panel → TP4056 → LM2596 구조의 안정적인 전원 설계
- 로드셀 분산 배치를 통한 무게 감지 정확도 향상
- 방수·방진 스피커 적용으로 옥외 환경 대응
- 조도 센서 연동을 통한 주·야간 자동 동작

## 기대 효과
- 지하식 소화전 주변 불법 주정차 예방
- 화재 발생 시 소화전 접근성 및 대응 속도 향상
- 친환경 에너지 활용을 통한 유지 비용 절감
- 공공 안전 인프라로의 확장 가능성
