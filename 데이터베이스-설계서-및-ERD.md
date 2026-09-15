# 스터디룸 예약 관리 시스템 데이터베이스 설계서 및 ERD

## 1. 문서 개요

### 1.1 목적

본 문서는 스터디룸 예약 관리 시스템에서 사용할 테이블, 컬럼, 제약조건, 관계, 인덱스와 트랜잭션 범위를 정의합니다. 구현 과정에서 팀원들이 동일한 데이터 구조와 업무 규칙을 사용하고, 예약 중복 및 동시 요청을 일관되게 처리하는 것을 목적으로 합니다.

### 1.2 적용 환경

| 구분 | 내용 |
| --- | --- |
| 데이터베이스 | MySQL 8.0 |
| 데이터 접근 | Java JDBC |
| 데이터베이스명 | `study_room_reservation` |

### 1.3 설계 원칙

- 각 테이블은 자동 증가 숫자 ID를 기본 키로 사용합니다.
- 외래 키로 테이블 간의 참조 관계를 보장합니다.
- 비밀번호는 평문이 아닌 단방향 해시값만 저장합니다.
- 회원 탈퇴와 예약 취소는 행을 삭제하지 않고 상태값으로 관리합니다. 회원 탈퇴 시 데이터를 삭제하지 않고 `status`를 `WITHDRAWN`으로 변경합니다. 탈퇴 회원의 이메일은 그대로 보존하며 신규 회원가입 시에도 중복 대상으로 취급합니다.
- 스터디룸에는 상태 및 삭제 관련 컬럼을 두지 않습니다.
- 예약 시 계산한 이용 금액은 `reservation` 테이블에 저장합니다.
- 예약 취소와 환불 요청 생성은 하나의 트랜잭션으로 처리합니다.
- 예약 가능 여부 확인과 예약 생성은 잠금을 포함한 하나의 트랜잭션으로 처리합니다.
- 생성·수정·처리 일시와 처리 담당자 등의 감사 정보는 저장하지 않습니다.

---

## 2. 테이블 목록

| 테이블 | 설명 |
| --- | --- |
| `users` | 일반 회원과 관리자 계정, 권한 및 탈퇴 상태를 저장합니다. |
| `study_room` | 스터디룸의 이름, 수용 인원과 시간당 이용료를 저장합니다. |
| `reservation` | 회원의 스터디룸 예약 시간, 예약 당시 금액과 상태를 저장합니다. |
| `refund` | 취소된 예약의 환불 요청 및 처리 상태를 저장합니다. |

---

## 3. 테이블 상세 설계

### 3.1 `users`

일반 회원과 관리자를 하나의 테이블에서 관리합니다. 비회원 `GUEST`는 로그인하지 않은 사용자를 뜻하므로 데이터베이스에 저장하지 않습니다.

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `user_id` | `BIGINT UNSIGNED` | 불가 | 자동 증가 | PK | 회원 고유번호 |
| `email` | `VARCHAR(255)` | 불가 | 없음 | UNIQUE | 로그인 이메일 |
| `password_hash` | `VARCHAR(255)` | 불가 | 없음 |  | 단방향 비밀번호 해시값 |
| `name` | `VARCHAR(50)` | 불가 | 없음 |  | 회원 이름 |
| `role` | `ENUM('USER', 'ADMIN')` | 불가 | `USER` |  | 회원 권한 |
| `status` | `ENUM('ACTIVE', 'WITHDRAWN')` | 불가 | `ACTIVE` |  | 회원 상태 |

#### 회원 규칙

- 회원가입 시 `role = 'USER'`, `status = 'ACTIVE'`를 기본값으로 저장합니다.
- 로그인은 `status = 'ACTIVE'`인 계정만 허용합니다.
- 회원 탈퇴 시 `status`를 `WITHDRAWN`으로 변경합니다.
- 회원 상태는 `ACTIVE`에서 `WITHDRAWN`으로만 변경할 수 있습니다.
- 회원 복구와 관리자의 회원 강제 탈퇴 기능은 구현하지 않습니다.
- 회원 탈퇴가 완료되면 현재 로그인 세션을 종료합니다.
- 평문 비밀번호는 데이터베이스, 로그 또는 예외 메시지에 저장하지 않습니다.

### 3.2 `study_room`

예약 대상이 되는 스터디룸의 기본 정보를 저장합니다.

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `room_id` | `BIGINT UNSIGNED` | 불가 | 자동 증가 | PK | 스터디룸 고유번호 |
| `name` | `VARCHAR(100)` | 불가 | 없음 | UNIQUE | 스터디룸 이름 |
| `capacity` | `INT UNSIGNED` | 불가 | 없음 | `capacity > 0` | 최대 수용 인원 |
| `hourly_rate` | `DECIMAL(10, 2)` | 불가 | 없음 | `hourly_rate >= 0` | 시간당 이용료 |

#### 스터디룸 규칙

- 모든 사용자가 스터디룸 목록과 상세 정보를 조회할 수 있습니다.
- 스터디룸 등록과 수정은 관리자만 수행할 수 있습니다.
- 상태 및 삭제 관련 컬럼을 두지 않습니다.
- 방 폐쇄, 종료, 재개와 삭제 기능은 구현하지 않습니다.
- 스터디룸 이용료가 변경되어도 기존 예약의 `total_price`는 변경하지 않습니다.

### 3.3 `reservation`

회원과 스터디룸을 연결하고 예약 시간, 예약 당시 금액과 상태를 저장합니다.

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `reservation_id` | `BIGINT UNSIGNED` | 불가 | 자동 증가 | PK | 예약 고유번호 |
| `user_id` | `BIGINT UNSIGNED` | 불가 | 없음 | FK → `users.user_id` | 예약 회원 |
| `room_id` | `BIGINT UNSIGNED` | 불가 | 없음 | FK → `study_room.room_id` | 예약 스터디룸 |
| `start_time` | `DATETIME` | 불가 | 없음 |  | 예약 시작 일시 |
| `end_time` | `DATETIME` | 불가 | 없음 | `end_time > start_time` | 예약 종료 일시 |
| `total_price` | `DECIMAL(10, 2)` | 불가 | 없음 | `total_price >= 0` | 예약 당시 총 이용 금액 |
| `status` | `ENUM('CONFIRMED', 'CANCELLED')` | 불가 | `CONFIRMED` |  | 예약 상태 |

#### 예약 규칙

- 예약 생성은 `ACTIVE` 상태의 `USER`만 수행할 수 있습니다.
- 관리자는 예약을 신청할 수 없습니다.
- 예약 상태는 `CONFIRMED`에서 `CANCELLED`로만 변경할 수 있습니다.
- 예약 취소 시 행을 삭제하지 않고 `status`를 변경합니다.
- 회원은 본인의 예약만 조회·취소할 수 있습니다.
- 관리자는 전체 예약을 조회할 수 있지만, 예약을 신청하거나 취소할 수 없습니다.
- `CANCELLED` 예약은 시간 중복 검사 대상에서 제외합니다.
- 기존 예약과 새 예약이 다음 두 조건을 모두 만족하면 시간이 겹친 것으로 판단합니다.

```text
기존 start_time < 새 end_time
기존 end_time   > 새 start_time
```

기존 예약의 종료 시각과 새 예약의 시작 시각이 같으면 시간이 겹치지 않습니다.

### 3.4 `refund`

예약 취소 시 생성되는 환불 요청과 처리 상태를 저장합니다. 실제 결제 취소나 금액 송금은 수행하지 않습니다.

| 컬럼 | 데이터 타입 | NULL | 기본값 | 키·제약조건 | 설명 |
| --- | --- | --- | --- | --- | --- |
| `refund_id` | `BIGINT UNSIGNED` | 불가 | 자동 증가 | PK | 환불 요청 고유번호 |
| `reservation_id` | `BIGINT UNSIGNED` | 불가 | 없음 | FK → `reservation.reservation_id`, UNIQUE | 취소된 예약 |
| `status` | `ENUM('REQUESTED', 'APPROVED', 'REJECTED')` | 불가 | `REQUESTED` |  | 환불 처리 상태 |

#### 환불 규칙

- 예약 취소와 동시에 `REQUESTED` 상태의 환불 요청을 생성합니다.
- `reservation_id`에 UNIQUE 제약조건을 적용하여 예약 한 건당 환불 요청 한 건만 허용합니다.
- 환불 상태는 `REQUESTED`에서 `APPROVED` 또는 `REJECTED`로만 변경할 수 있습니다.
- 관리자는 전체 환불 목록을 조회하고 환불 요청을 승인하거나 거절할 수 있습니다.
- 처리 완료된 환불 요청은 다시 승인하거나 거절할 수 없습니다.
- 환불을 처리한 관리자와 처리 일시는 기록하지 않습니다.

---

## 4. 테이블 관계

| 테이블 A | 테이블 B | 관계 | 설명 |
| --- | --- | --- | --- |
| `users` | `reservation` | 1:N | 회원 한 명은 여러 예약을 생성할 수 있고, 각 예약은 회원 한 명에게 속합니다. |
| `study_room` | `reservation` | 1:N | 스터디룸 하나에는 여러 예약이 등록될 수 있고, 각 예약은 스터디룸 하나에 속합니다. |
| `reservation` | `refund` | 1:1 | 예약 한 건에는 환불 요청 한 건만 연결할 수 있고, 각 환불 요청은 예약 한 건에 속합니다. |

### 4.1 ERD

```mermaid
flowchart LR
    users["users<br/>회원<br/><br/>user_id : 회원 ID<br/>email : 이메일<br/>password_hash : 비밀번호 해시<br/>name : 이름<br/>role : 권한<br/>status : 회원 상태"]

    study_room["study_room<br/>스터디룸<br/><br/>room_id : 스터디룸 ID<br/>name : 스터디룸명<br/>capacity : 수용 인원<br/>hourly_rate : 시간당 이용료"]

    reservation["reservation<br/>예약<br/><br/>reservation_id : 예약 ID<br/>user_id : 회원 ID<br/>room_id : 스터디룸 ID<br/>start_time : 예약 시작 일시<br/>end_time : 예약 종료 일시<br/>total_price : 총 이용 금액<br/>status : 예약 상태"]

    refund["refund<br/>환불<br/><br/>refund_id : 환불 ID<br/>reservation_id : 예약 ID<br/>status : 환불 상태"]

    users -->|"1 : N"| reservation
    study_room -->|"1 : N"| reservation
    reservation -->|"1 : 1"| refund
```

---

## 5. 키와 제약조건

### 5.1 기본 키

모든 테이블은 `BIGINT UNSIGNED AUTO_INCREMENT` 기본 키를 사용합니다. 이메일이나 스터디룸 이름이 아닌 숫자 ID로 테이블 간 관계를 연결합니다.

### 5.2 외래 키

| 외래 키 | 참조 대상 | 삭제 정책 | 설명 |
| --- | --- | --- | --- |
| `reservation.user_id` | `users.user_id` | `ON DELETE RESTRICT` | 예약이 연결된 회원의 물리 삭제를 막습니다. |
| `reservation.room_id` | `study_room.room_id` | `ON DELETE RESTRICT` | 예약이 연결된 스터디룸의 물리 삭제를 막습니다. |
| `refund.reservation_id` | `reservation.reservation_id` | `ON DELETE RESTRICT` | 환불 요청이 연결된 예약의 물리 삭제를 막습니다. |

### 5.3 애플리케이션에서 검사할 조건

데이터베이스 제약조건만으로 표현하기 어렵거나 현재 사용자의 정보가 필요한 규칙은 Java에서 검사합니다.

- 로그인 여부와 회원의 `ACTIVE` 상태
- 사용자의 `USER`, `ADMIN` 권한
- 회원 정보, 예약과 환불의 소유권
- 예약 시간의 중복 여부
- 예약 및 환불 상태의 변경 가능 여부
- 예약 시간과 시간당 이용료를 이용한 `total_price` 계산

---

## 6. 인덱스 설계

| 인덱스 | 컬럼 | 목적 |
| --- | --- | --- |
| `uk_users_email` | `users(email)` | 이메일 중복 가입 방지 및 로그인 조회 |
| `uk_study_room_name` | `study_room(name)` | 스터디룸 이름 중복 방지 |
| `idx_reservation_user` | `reservation(user_id)` | 회원별 예약 목록 조회 |
| `idx_reservation_room_time` | `reservation(room_id, status, start_time, end_time)` | 스터디룸별 예약 시간 중복 조회 |
| `uk_refund_reservation` | `refund(reservation_id)` | 예약 한 건당 환불 요청 한 건 보장 |
| `idx_refund_status` | `refund(status)` | 관리자의 상태별 전체 환불 목록 조회 |

`UNIQUE` 제약조건은 인덱스를 함께 생성하므로 같은 컬럼에 일반 인덱스를 중복 생성하지 않습니다.

---

## 7. 트랜잭션 및 동시성 제어

### 7.1 예약 생성

예약 생성은 다음 과정을 하나의 트랜잭션에서 처리합니다.

```text
트랜잭션 시작
→ 예약 대상 study_room 행 잠금
→ CONFIRMED 예약의 시간 중복 재조회
→ 중복이면 Rollback 후 실패 반환
→ 중복이 아니면 reservation INSERT
→ Commit
```

예약하려는 스터디룸 행을 잠그는 SQL은 다음과 같습니다.

```sql
SELECT room_id
FROM study_room
WHERE room_id = ?
FOR UPDATE;
```

잠금 획득 후 예약 시간의 중복 여부를 조회합니다.

```sql
SELECT reservation_id
FROM reservation
WHERE room_id = ?
  AND status = 'CONFIRMED'
  AND start_time < ?
  AND end_time > ?
LIMIT 1;
```

바인딩 순서는 `room_id`, 새 예약의 `end_time`, 새 예약의 `start_time`입니다.

#### 잠금 대상 선정 이유

새로운 예약은 아직 데이터베이스에 행이 존재하지 않으므로 그 예약 행을 미리 잠글 수 없습니다. 대신 항상 존재하는 `study_room` 행을 먼저 잠그면 같은 방에 대한 예약 요청을 순서대로 처리할 수 있습니다.

첫 번째 요청이 Commit된 뒤 다음 요청이 최신 예약 목록을 다시 확인하므로, 시간이 겹치는 동시 요청 중 한 건만 성공합니다. 서로 다른 스터디룸은 각각 다른 행을 잠그므로 동시에 예약할 수 있습니다.

#### 잠금 처리 규칙

- 잠금, 중복 조회와 예약 등록에는 같은 JDBC `Connection`을 사용합니다.
- `setAutoCommit(false)`를 실행한 뒤 잠금을 획득합니다.
- 잠금을 획득한 뒤 최신 예약을 기준으로 중복 여부를 판단합니다.
- 성공 시 `commit()`, 중복 또는 오류 발생 시 `rollback()`합니다.
- 트랜잭션이 끝날 때까지 해당 Connection을 다른 작업과 공유하지 않습니다.
- 작업 종료 시 JDBC 자원을 닫고 Auto Commit 설정을 복구합니다.

### 7.2 예약 취소와 환불 요청 생성

```text
트랜잭션 시작
→ 대상 예약 행 잠금
→ 예약 조회 및 취소 권한 확인
→ CONFIRMED 예약을 CANCELLED로 변경
→ REQUESTED 환불 요청 INSERT
→ Commit
```

다음 상황에서는 전체 작업을 Rollback합니다.

- 대상 예약이 존재하지 않는 경우
- 회원이 다른 회원의 예약을 취소하려는 경우
- 예약이 이미 `CANCELLED` 상태인 경우
- 해당 예약의 환불 요청이 이미 존재하는 경우
- 예약 상태 변경 또는 환불 요청 생성 중 오류가 발생한 경우

동일 예약에 대한 중복 취소를 방지하기 위해 대상 예약 행을 `FOR UPDATE`로 잠근 뒤 상태를 확인합니다.

### 7.3 환불 승인·거절

관리자는 `REQUESTED` 상태의 환불 요청만 승인하거나 거절할 수 있습니다. 처리 대상 환불 행을 `FOR UPDATE`로 잠근 뒤 상태를 다시 확인하고 `APPROVED` 또는 `REJECTED`로 변경합니다. 이미 처리된 요청은 Rollback 후 실패 처리합니다.

---

## 8. DDL 초안

다음 SQL은 위 설계를 MySQL 8.0에 구현하기 위한 초안입니다.

```sql
CREATE DATABASE study_room_reservation;

USE study_room_reservation;

CREATE TABLE users (
    user_id       BIGINT UNSIGNED             NOT NULL AUTO_INCREMENT COMMENT '회원 고유번호'
  , email         VARCHAR(255)                NOT NULL                COMMENT '로그인 이메일'
  , password_hash VARCHAR(255)                NOT NULL                COMMENT '단방향 비밀번호 해시값'
  , name          VARCHAR(50)                 NOT NULL                COMMENT '회원 이름'
  , role          ENUM('USER', 'ADMIN')       NOT NULL DEFAULT 'USER' COMMENT '회원 권한'
  , status        ENUM('ACTIVE', 'WITHDRAWN') NOT NULL DEFAULT 'ACTIVE' COMMENT '회원 상태'
  , CONSTRAINT pk_users PRIMARY KEY (user_id)
  , CONSTRAINT uk_users_email UNIQUE (email)
) COMMENT = '회원';

CREATE TABLE study_room (
    room_id     BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '스터디룸 고유번호'
  , name        VARCHAR(100)    NOT NULL                COMMENT '스터디룸 이름'
  , capacity    INT UNSIGNED    NOT NULL                COMMENT '최대 수용 인원'
  , hourly_rate DECIMAL(10, 2)  NOT NULL                COMMENT '시간당 이용료'
  , CONSTRAINT pk_study_room PRIMARY KEY (room_id)
  , CONSTRAINT uk_study_room_name UNIQUE (name)
  , CONSTRAINT chk_study_room_capacity CHECK (capacity > 0)
  , CONSTRAINT chk_study_room_hourly_rate CHECK (hourly_rate >= 0)
) COMMENT = '스터디룸';

CREATE TABLE reservation (
    reservation_id BIGINT UNSIGNED                NOT NULL AUTO_INCREMENT COMMENT '예약 고유번호'
  , user_id         BIGINT UNSIGNED                NOT NULL                COMMENT '예약 회원 고유번호'
  , room_id         BIGINT UNSIGNED                NOT NULL                COMMENT '스터디룸 고유번호'
  , start_time      DATETIME                       NOT NULL                COMMENT '예약 시작 일시'
  , end_time        DATETIME                       NOT NULL                COMMENT '예약 종료 일시'
  , total_price     DECIMAL(10, 2)                 NOT NULL                COMMENT '예약 당시 총 이용 금액'
  , status          ENUM('CONFIRMED', 'CANCELLED') NOT NULL DEFAULT 'CONFIRMED' COMMENT '예약 상태'
  , CONSTRAINT pk_reservation PRIMARY KEY (reservation_id)
  , CONSTRAINT fk_reservation_user FOREIGN KEY (user_id)
        REFERENCES users (user_id)
        ON UPDATE RESTRICT
        ON DELETE RESTRICT
  , CONSTRAINT fk_reservation_room FOREIGN KEY (room_id)
        REFERENCES study_room (room_id)
        ON UPDATE RESTRICT
        ON DELETE RESTRICT
  , CONSTRAINT chk_reservation_time CHECK (end_time > start_time)
  , CONSTRAINT chk_reservation_total_price CHECK (total_price >= 0)
  , INDEX idx_reservation_user (user_id)
  , INDEX idx_reservation_room_time (room_id, status, start_time, end_time)
) COMMENT = '예약';

CREATE TABLE refund (
    refund_id      BIGINT UNSIGNED                           NOT NULL AUTO_INCREMENT COMMENT '환불 요청 고유번호'
  , reservation_id BIGINT UNSIGNED                           NOT NULL                COMMENT '예약 고유번호'
  , status          ENUM('REQUESTED', 'APPROVED', 'REJECTED') NOT NULL DEFAULT 'REQUESTED' COMMENT '환불 처리 상태'
  , CONSTRAINT pk_refund PRIMARY KEY (refund_id)
  , CONSTRAINT uk_refund_reservation UNIQUE (reservation_id)
  , CONSTRAINT fk_refund_reservation FOREIGN KEY (reservation_id)
        REFERENCES reservation (reservation_id)
        ON UPDATE RESTRICT
        ON DELETE RESTRICT
  , INDEX idx_refund_status (status)
) COMMENT = '환불 요청';
```

## 9. DCL 초안
```sql
CREATE USER 'testuser1'@'localhost' IDENTIFIED BY '*********';
GRANT ALL PRIVILEGES ON `study_room_reservation`.* TO 'testuser1'@'localhost';
```

## 10. 테스트용 DML
<details>
<summary>테스트용 DML 펼치기・접기</summary>

```sql
-- 스터디룸 예약 관리 시스템 테스트 데이터
-- 빈 테이블에서 최초 1회 실행합니다.
-- 모든 테스트 계정의 공통 비밀번호: password
-- 구성: 회원 120건, 스터디룸 12건, 예약 360건, 환불 72건

USE study_room_reservation;

START TRANSACTION;

-- 1. 회원 데이터
INSERT INTO users (
    user_id
  , email
  , password_hash
  , name
  , role
  , status
) VALUES
    (1, 'admin01@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트관리자01', 'ADMIN', 'ACTIVE')
  , (2, 'admin02@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트관리자02', 'ADMIN', 'ACTIVE')
  , (3, 'admin03@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트관리자03', 'ADMIN', 'ACTIVE')
  , (4, 'user004@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원004', 'USER', 'ACTIVE')
  , (5, 'user005@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원005', 'USER', 'ACTIVE')
  , (6, 'user006@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원006', 'USER', 'ACTIVE')
  , (7, 'user007@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원007', 'USER', 'ACTIVE')
  , (8, 'user008@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원008', 'USER', 'ACTIVE')
  , (9, 'user009@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원009', 'USER', 'ACTIVE')
  , (10, 'user010@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원010', 'USER', 'ACTIVE')
  , (11, 'user011@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원011', 'USER', 'ACTIVE')
  , (12, 'user012@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원012', 'USER', 'ACTIVE')
  , (13, 'user013@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원013', 'USER', 'ACTIVE')
  , (14, 'user014@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원014', 'USER', 'ACTIVE')
  , (15, 'user015@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원015', 'USER', 'ACTIVE')
  , (16, 'user016@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원016', 'USER', 'ACTIVE')
  , (17, 'user017@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원017', 'USER', 'ACTIVE')
  , (18, 'user018@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원018', 'USER', 'ACTIVE')
  , (19, 'user019@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원019', 'USER', 'ACTIVE')
  , (20, 'user020@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원020', 'USER', 'ACTIVE')
  , (21, 'user021@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원021', 'USER', 'ACTIVE')
  , (22, 'user022@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원022', 'USER', 'ACTIVE')
  , (23, 'user023@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원023', 'USER', 'ACTIVE')
  , (24, 'user024@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원024', 'USER', 'ACTIVE')
  , (25, 'user025@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원025', 'USER', 'ACTIVE')
  , (26, 'user026@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원026', 'USER', 'ACTIVE')
  , (27, 'user027@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원027', 'USER', 'ACTIVE')
  , (28, 'user028@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원028', 'USER', 'ACTIVE')
  , (29, 'user029@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원029', 'USER', 'ACTIVE')
  , (30, 'user030@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원030', 'USER', 'ACTIVE')
  , (31, 'user031@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원031', 'USER', 'ACTIVE')
  , (32, 'user032@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원032', 'USER', 'ACTIVE')
  , (33, 'user033@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원033', 'USER', 'ACTIVE')
  , (34, 'user034@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원034', 'USER', 'ACTIVE')
  , (35, 'user035@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원035', 'USER', 'ACTIVE')
  , (36, 'user036@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원036', 'USER', 'ACTIVE')
  , (37, 'user037@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원037', 'USER', 'ACTIVE')
  , (38, 'user038@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원038', 'USER', 'ACTIVE')
  , (39, 'user039@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원039', 'USER', 'ACTIVE')
  , (40, 'user040@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원040', 'USER', 'ACTIVE')
  , (41, 'user041@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원041', 'USER', 'ACTIVE')
  , (42, 'user042@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원042', 'USER', 'ACTIVE')
  , (43, 'user043@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원043', 'USER', 'ACTIVE')
  , (44, 'user044@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원044', 'USER', 'ACTIVE')
  , (45, 'user045@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원045', 'USER', 'ACTIVE')
  , (46, 'user046@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원046', 'USER', 'ACTIVE')
  , (47, 'user047@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원047', 'USER', 'ACTIVE')
  , (48, 'user048@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원048', 'USER', 'ACTIVE')
  , (49, 'user049@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원049', 'USER', 'ACTIVE')
  , (50, 'user050@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원050', 'USER', 'ACTIVE')
  , (51, 'user051@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원051', 'USER', 'ACTIVE')
  , (52, 'user052@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원052', 'USER', 'ACTIVE')
  , (53, 'user053@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원053', 'USER', 'ACTIVE')
  , (54, 'user054@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원054', 'USER', 'ACTIVE')
  , (55, 'user055@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원055', 'USER', 'ACTIVE')
  , (56, 'user056@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원056', 'USER', 'ACTIVE')
  , (57, 'user057@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원057', 'USER', 'ACTIVE')
  , (58, 'user058@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원058', 'USER', 'ACTIVE')
  , (59, 'user059@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원059', 'USER', 'ACTIVE')
  , (60, 'user060@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원060', 'USER', 'ACTIVE')
  , (61, 'user061@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원061', 'USER', 'ACTIVE')
  , (62, 'user062@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원062', 'USER', 'ACTIVE')
  , (63, 'user063@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원063', 'USER', 'ACTIVE')
  , (64, 'user064@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원064', 'USER', 'ACTIVE')
  , (65, 'user065@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원065', 'USER', 'ACTIVE')
  , (66, 'user066@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원066', 'USER', 'ACTIVE')
  , (67, 'user067@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원067', 'USER', 'ACTIVE')
  , (68, 'user068@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원068', 'USER', 'ACTIVE')
  , (69, 'user069@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원069', 'USER', 'ACTIVE')
  , (70, 'user070@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원070', 'USER', 'ACTIVE')
  , (71, 'user071@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원071', 'USER', 'ACTIVE')
  , (72, 'user072@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원072', 'USER', 'ACTIVE')
  , (73, 'user073@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원073', 'USER', 'ACTIVE')
  , (74, 'user074@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원074', 'USER', 'ACTIVE')
  , (75, 'user075@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원075', 'USER', 'ACTIVE')
  , (76, 'user076@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원076', 'USER', 'ACTIVE')
  , (77, 'user077@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원077', 'USER', 'ACTIVE')
  , (78, 'user078@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원078', 'USER', 'ACTIVE')
  , (79, 'user079@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원079', 'USER', 'ACTIVE')
  , (80, 'user080@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원080', 'USER', 'ACTIVE')
  , (81, 'user081@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원081', 'USER', 'ACTIVE')
  , (82, 'user082@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원082', 'USER', 'ACTIVE')
  , (83, 'user083@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원083', 'USER', 'ACTIVE')
  , (84, 'user084@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원084', 'USER', 'ACTIVE')
  , (85, 'user085@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원085', 'USER', 'ACTIVE')
  , (86, 'user086@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원086', 'USER', 'ACTIVE')
  , (87, 'user087@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원087', 'USER', 'ACTIVE')
  , (88, 'user088@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원088', 'USER', 'ACTIVE')
  , (89, 'user089@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원089', 'USER', 'ACTIVE')
  , (90, 'user090@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원090', 'USER', 'ACTIVE')
  , (91, 'user091@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원091', 'USER', 'ACTIVE')
  , (92, 'user092@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원092', 'USER', 'ACTIVE')
  , (93, 'user093@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원093', 'USER', 'ACTIVE')
  , (94, 'user094@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원094', 'USER', 'ACTIVE')
  , (95, 'user095@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원095', 'USER', 'ACTIVE')
  , (96, 'user096@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원096', 'USER', 'ACTIVE')
  , (97, 'user097@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원097', 'USER', 'ACTIVE')
  , (98, 'user098@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원098', 'USER', 'ACTIVE')
  , (99, 'user099@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원099', 'USER', 'ACTIVE')
  , (100, 'user100@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원100', 'USER', 'ACTIVE')
  , (101, 'user101@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원101', 'USER', 'ACTIVE')
  , (102, 'user102@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원102', 'USER', 'ACTIVE')
  , (103, 'user103@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원103', 'USER', 'ACTIVE')
  , (104, 'user104@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원104', 'USER', 'ACTIVE')
  , (105, 'user105@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원105', 'USER', 'ACTIVE')
  , (106, 'user106@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원106', 'USER', 'ACTIVE')
  , (107, 'user107@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원107', 'USER', 'ACTIVE')
  , (108, 'user108@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원108', 'USER', 'ACTIVE')
  , (109, 'user109@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원109', 'USER', 'ACTIVE')
  , (110, 'user110@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원110', 'USER', 'ACTIVE')
  , (111, 'user111@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원111', 'USER', 'WITHDRAWN')
  , (112, 'user112@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원112', 'USER', 'WITHDRAWN')
  , (113, 'user113@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원113', 'USER', 'WITHDRAWN')
  , (114, 'user114@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원114', 'USER', 'WITHDRAWN')
  , (115, 'user115@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원115', 'USER', 'WITHDRAWN')
  , (116, 'user116@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원116', 'USER', 'WITHDRAWN')
  , (117, 'user117@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원117', 'USER', 'WITHDRAWN')
  , (118, 'user118@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원118', 'USER', 'WITHDRAWN')
  , (119, 'user119@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원119', 'USER', 'WITHDRAWN')
  , (120, 'user120@studyroom.test', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '테스트회원120', 'USER', 'WITHDRAWN');

-- 2. 스터디룸 데이터
INSERT INTO study_room (
    room_id
  , name
  , capacity
  , hourly_rate
) VALUES
    (1, 'A101', 4, 10000.00)
  , (2, 'A102', 6, 12000.00)
  , (3, 'A103', 8, 15000.00)
  , (4, 'A104', 10, 18000.00)
  , (5, 'B201', 4, 11000.00)
  , (6, 'B202', 6, 13000.00)
  , (7, 'B203', 8, 16000.00)
  , (8, 'B204', 12, 22000.00)
  , (9, 'C301', 2, 8000.00)
  , (10, 'C302', 5, 12000.00)
  , (11, 'C303', 10, 20000.00)
  , (12, 'C304', 16, 30000.00);

-- 3. 예약 데이터
-- 방별로 10일 동안 09~11시, 12~14시, 15~17시 예약을 생성합니다.
-- reservation_id가 5의 배수인 예약 72건은 취소 상태입니다.
INSERT INTO reservation (
    reservation_id
  , user_id
  , room_id
  , start_time
  , end_time
  , total_price
  , status
) VALUES
    (1, 11, 1, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 20000.00, 'CONFIRMED')
  , (2, 18, 1, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 20000.00, 'CONFIRMED')
  , (3, 25, 1, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 20000.00, 'CONFIRMED')
  , (4, 32, 2, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 24000.00, 'CONFIRMED')
  , (5, 39, 2, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 24000.00, 'CANCELLED')
  , (6, 46, 2, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 24000.00, 'CONFIRMED')
  , (7, 53, 3, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 30000.00, 'CONFIRMED')
  , (8, 60, 3, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 30000.00, 'CONFIRMED')
  , (9, 67, 3, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 30000.00, 'CONFIRMED')
  , (10, 74, 4, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 36000.00, 'CANCELLED')
  , (11, 81, 4, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 36000.00, 'CONFIRMED')
  , (12, 88, 4, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 36000.00, 'CONFIRMED')
  , (13, 95, 5, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 22000.00, 'CONFIRMED')
  , (14, 102, 5, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 22000.00, 'CONFIRMED')
  , (15, 109, 5, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 22000.00, 'CANCELLED')
  , (16, 9, 6, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 26000.00, 'CONFIRMED')
  , (17, 16, 6, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 26000.00, 'CONFIRMED')
  , (18, 23, 6, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 26000.00, 'CONFIRMED')
  , (19, 30, 7, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 32000.00, 'CONFIRMED')
  , (20, 37, 7, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 32000.00, 'CANCELLED')
  , (21, 44, 7, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 32000.00, 'CONFIRMED')
  , (22, 51, 8, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 44000.00, 'CONFIRMED')
  , (23, 58, 8, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 44000.00, 'CONFIRMED')
  , (24, 65, 8, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 44000.00, 'CONFIRMED')
  , (25, 72, 9, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 16000.00, 'CANCELLED')
  , (26, 79, 9, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 16000.00, 'CONFIRMED')
  , (27, 86, 9, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 16000.00, 'CONFIRMED')
  , (28, 93, 10, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 24000.00, 'CONFIRMED')
  , (29, 100, 10, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 24000.00, 'CONFIRMED')
  , (30, 107, 10, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 24000.00, 'CANCELLED')
  , (31, 7, 11, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 40000.00, 'CONFIRMED')
  , (32, 14, 11, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 40000.00, 'CONFIRMED')
  , (33, 21, 11, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 40000.00, 'CONFIRMED')
  , (34, 28, 12, '2026-09-14 09:00:00', '2026-09-14 11:00:00', 60000.00, 'CONFIRMED')
  , (35, 35, 12, '2026-09-14 12:00:00', '2026-09-14 14:00:00', 60000.00, 'CANCELLED')
  , (36, 42, 12, '2026-09-14 15:00:00', '2026-09-14 17:00:00', 60000.00, 'CONFIRMED')
  , (37, 49, 1, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 20000.00, 'CONFIRMED')
  , (38, 56, 1, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 20000.00, 'CONFIRMED')
  , (39, 63, 1, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 20000.00, 'CONFIRMED')
  , (40, 70, 2, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 24000.00, 'CANCELLED')
  , (41, 77, 2, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 24000.00, 'CONFIRMED')
  , (42, 84, 2, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 24000.00, 'CONFIRMED')
  , (43, 91, 3, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 30000.00, 'CONFIRMED')
  , (44, 98, 3, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 30000.00, 'CONFIRMED')
  , (45, 105, 3, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 30000.00, 'CANCELLED')
  , (46, 5, 4, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 36000.00, 'CONFIRMED')
  , (47, 12, 4, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 36000.00, 'CONFIRMED')
  , (48, 19, 4, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 36000.00, 'CONFIRMED')
  , (49, 26, 5, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 22000.00, 'CONFIRMED')
  , (50, 33, 5, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 22000.00, 'CANCELLED')
  , (51, 40, 5, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 22000.00, 'CONFIRMED')
  , (52, 47, 6, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 26000.00, 'CONFIRMED')
  , (53, 54, 6, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 26000.00, 'CONFIRMED')
  , (54, 61, 6, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 26000.00, 'CONFIRMED')
  , (55, 68, 7, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 32000.00, 'CANCELLED')
  , (56, 75, 7, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 32000.00, 'CONFIRMED')
  , (57, 82, 7, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 32000.00, 'CONFIRMED')
  , (58, 89, 8, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 44000.00, 'CONFIRMED')
  , (59, 96, 8, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 44000.00, 'CONFIRMED')
  , (60, 103, 8, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 44000.00, 'CANCELLED')
  , (61, 110, 9, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 16000.00, 'CONFIRMED')
  , (62, 10, 9, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 16000.00, 'CONFIRMED')
  , (63, 17, 9, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 16000.00, 'CONFIRMED')
  , (64, 24, 10, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 24000.00, 'CONFIRMED')
  , (65, 31, 10, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 24000.00, 'CANCELLED')
  , (66, 38, 10, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 24000.00, 'CONFIRMED')
  , (67, 45, 11, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 40000.00, 'CONFIRMED')
  , (68, 52, 11, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 40000.00, 'CONFIRMED')
  , (69, 59, 11, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 40000.00, 'CONFIRMED')
  , (70, 66, 12, '2026-09-15 09:00:00', '2026-09-15 11:00:00', 60000.00, 'CANCELLED')
  , (71, 73, 12, '2026-09-15 12:00:00', '2026-09-15 14:00:00', 60000.00, 'CONFIRMED')
  , (72, 80, 12, '2026-09-15 15:00:00', '2026-09-15 17:00:00', 60000.00, 'CONFIRMED')
  , (73, 87, 1, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 20000.00, 'CONFIRMED')
  , (74, 94, 1, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 20000.00, 'CONFIRMED')
  , (75, 101, 1, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 20000.00, 'CANCELLED')
  , (76, 108, 2, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 24000.00, 'CONFIRMED')
  , (77, 8, 2, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 24000.00, 'CONFIRMED')
  , (78, 15, 2, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 24000.00, 'CONFIRMED')
  , (79, 22, 3, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 30000.00, 'CONFIRMED')
  , (80, 29, 3, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 30000.00, 'CANCELLED')
  , (81, 36, 3, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 30000.00, 'CONFIRMED')
  , (82, 43, 4, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 36000.00, 'CONFIRMED')
  , (83, 50, 4, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 36000.00, 'CONFIRMED')
  , (84, 57, 4, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 36000.00, 'CONFIRMED')
  , (85, 64, 5, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 22000.00, 'CANCELLED')
  , (86, 71, 5, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 22000.00, 'CONFIRMED')
  , (87, 78, 5, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 22000.00, 'CONFIRMED')
  , (88, 85, 6, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 26000.00, 'CONFIRMED')
  , (89, 92, 6, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 26000.00, 'CONFIRMED')
  , (90, 99, 6, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 26000.00, 'CANCELLED')
  , (91, 106, 7, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 32000.00, 'CONFIRMED')
  , (92, 6, 7, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 32000.00, 'CONFIRMED')
  , (93, 13, 7, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 32000.00, 'CONFIRMED')
  , (94, 20, 8, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 44000.00, 'CONFIRMED')
  , (95, 27, 8, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 44000.00, 'CANCELLED')
  , (96, 34, 8, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 44000.00, 'CONFIRMED')
  , (97, 41, 9, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 16000.00, 'CONFIRMED')
  , (98, 48, 9, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 16000.00, 'CONFIRMED')
  , (99, 55, 9, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 16000.00, 'CONFIRMED')
  , (100, 62, 10, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 24000.00, 'CANCELLED')
  , (101, 69, 10, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 24000.00, 'CONFIRMED')
  , (102, 76, 10, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 24000.00, 'CONFIRMED')
  , (103, 83, 11, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 40000.00, 'CONFIRMED')
  , (104, 90, 11, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 40000.00, 'CONFIRMED')
  , (105, 97, 11, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 40000.00, 'CANCELLED')
  , (106, 104, 12, '2026-09-16 09:00:00', '2026-09-16 11:00:00', 60000.00, 'CONFIRMED')
  , (107, 4, 12, '2026-09-16 12:00:00', '2026-09-16 14:00:00', 60000.00, 'CONFIRMED')
  , (108, 11, 12, '2026-09-16 15:00:00', '2026-09-16 17:00:00', 60000.00, 'CONFIRMED')
  , (109, 18, 1, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 20000.00, 'CONFIRMED')
  , (110, 25, 1, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 20000.00, 'CANCELLED')
  , (111, 32, 1, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 20000.00, 'CONFIRMED')
  , (112, 39, 2, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 24000.00, 'CONFIRMED')
  , (113, 46, 2, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 24000.00, 'CONFIRMED')
  , (114, 53, 2, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 24000.00, 'CONFIRMED')
  , (115, 60, 3, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 30000.00, 'CANCELLED')
  , (116, 67, 3, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 30000.00, 'CONFIRMED')
  , (117, 74, 3, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 30000.00, 'CONFIRMED')
  , (118, 81, 4, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 36000.00, 'CONFIRMED')
  , (119, 88, 4, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 36000.00, 'CONFIRMED')
  , (120, 95, 4, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 36000.00, 'CANCELLED')
  , (121, 102, 5, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 22000.00, 'CONFIRMED')
  , (122, 109, 5, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 22000.00, 'CONFIRMED')
  , (123, 9, 5, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 22000.00, 'CONFIRMED')
  , (124, 16, 6, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 26000.00, 'CONFIRMED')
  , (125, 23, 6, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 26000.00, 'CANCELLED')
  , (126, 30, 6, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 26000.00, 'CONFIRMED')
  , (127, 37, 7, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 32000.00, 'CONFIRMED')
  , (128, 44, 7, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 32000.00, 'CONFIRMED')
  , (129, 51, 7, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 32000.00, 'CONFIRMED')
  , (130, 58, 8, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 44000.00, 'CANCELLED')
  , (131, 65, 8, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 44000.00, 'CONFIRMED')
  , (132, 72, 8, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 44000.00, 'CONFIRMED')
  , (133, 79, 9, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 16000.00, 'CONFIRMED')
  , (134, 86, 9, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 16000.00, 'CONFIRMED')
  , (135, 93, 9, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 16000.00, 'CANCELLED')
  , (136, 100, 10, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 24000.00, 'CONFIRMED')
  , (137, 107, 10, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 24000.00, 'CONFIRMED')
  , (138, 7, 10, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 24000.00, 'CONFIRMED')
  , (139, 14, 11, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 40000.00, 'CONFIRMED')
  , (140, 21, 11, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 40000.00, 'CANCELLED')
  , (141, 28, 11, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 40000.00, 'CONFIRMED')
  , (142, 35, 12, '2026-09-17 09:00:00', '2026-09-17 11:00:00', 60000.00, 'CONFIRMED')
  , (143, 42, 12, '2026-09-17 12:00:00', '2026-09-17 14:00:00', 60000.00, 'CONFIRMED')
  , (144, 49, 12, '2026-09-17 15:00:00', '2026-09-17 17:00:00', 60000.00, 'CONFIRMED')
  , (145, 56, 1, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 20000.00, 'CANCELLED')
  , (146, 63, 1, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 20000.00, 'CONFIRMED')
  , (147, 70, 1, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 20000.00, 'CONFIRMED')
  , (148, 77, 2, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 24000.00, 'CONFIRMED')
  , (149, 84, 2, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 24000.00, 'CONFIRMED')
  , (150, 91, 2, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 24000.00, 'CANCELLED')
  , (151, 98, 3, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 30000.00, 'CONFIRMED')
  , (152, 105, 3, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 30000.00, 'CONFIRMED')
  , (153, 5, 3, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 30000.00, 'CONFIRMED')
  , (154, 12, 4, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 36000.00, 'CONFIRMED')
  , (155, 19, 4, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 36000.00, 'CANCELLED')
  , (156, 26, 4, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 36000.00, 'CONFIRMED')
  , (157, 33, 5, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 22000.00, 'CONFIRMED')
  , (158, 40, 5, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 22000.00, 'CONFIRMED')
  , (159, 47, 5, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 22000.00, 'CONFIRMED')
  , (160, 54, 6, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 26000.00, 'CANCELLED')
  , (161, 61, 6, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 26000.00, 'CONFIRMED')
  , (162, 68, 6, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 26000.00, 'CONFIRMED')
  , (163, 75, 7, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 32000.00, 'CONFIRMED')
  , (164, 82, 7, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 32000.00, 'CONFIRMED')
  , (165, 89, 7, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 32000.00, 'CANCELLED')
  , (166, 96, 8, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 44000.00, 'CONFIRMED')
  , (167, 103, 8, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 44000.00, 'CONFIRMED')
  , (168, 110, 8, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 44000.00, 'CONFIRMED')
  , (169, 10, 9, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 16000.00, 'CONFIRMED')
  , (170, 17, 9, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 16000.00, 'CANCELLED')
  , (171, 24, 9, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 16000.00, 'CONFIRMED')
  , (172, 31, 10, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 24000.00, 'CONFIRMED')
  , (173, 38, 10, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 24000.00, 'CONFIRMED')
  , (174, 45, 10, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 24000.00, 'CONFIRMED')
  , (175, 52, 11, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 40000.00, 'CANCELLED')
  , (176, 59, 11, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 40000.00, 'CONFIRMED')
  , (177, 66, 11, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 40000.00, 'CONFIRMED')
  , (178, 73, 12, '2026-09-18 09:00:00', '2026-09-18 11:00:00', 60000.00, 'CONFIRMED')
  , (179, 80, 12, '2026-09-18 12:00:00', '2026-09-18 14:00:00', 60000.00, 'CONFIRMED')
  , (180, 87, 12, '2026-09-18 15:00:00', '2026-09-18 17:00:00', 60000.00, 'CANCELLED')
  , (181, 94, 1, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 20000.00, 'CONFIRMED')
  , (182, 101, 1, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 20000.00, 'CONFIRMED')
  , (183, 108, 1, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 20000.00, 'CONFIRMED')
  , (184, 8, 2, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 24000.00, 'CONFIRMED')
  , (185, 15, 2, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 24000.00, 'CANCELLED')
  , (186, 22, 2, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 24000.00, 'CONFIRMED')
  , (187, 29, 3, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 30000.00, 'CONFIRMED')
  , (188, 36, 3, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 30000.00, 'CONFIRMED')
  , (189, 43, 3, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 30000.00, 'CONFIRMED')
  , (190, 50, 4, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 36000.00, 'CANCELLED')
  , (191, 57, 4, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 36000.00, 'CONFIRMED')
  , (192, 64, 4, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 36000.00, 'CONFIRMED')
  , (193, 71, 5, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 22000.00, 'CONFIRMED')
  , (194, 78, 5, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 22000.00, 'CONFIRMED')
  , (195, 85, 5, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 22000.00, 'CANCELLED')
  , (196, 92, 6, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 26000.00, 'CONFIRMED')
  , (197, 99, 6, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 26000.00, 'CONFIRMED')
  , (198, 106, 6, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 26000.00, 'CONFIRMED')
  , (199, 6, 7, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 32000.00, 'CONFIRMED')
  , (200, 13, 7, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 32000.00, 'CANCELLED')
  , (201, 20, 7, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 32000.00, 'CONFIRMED')
  , (202, 27, 8, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 44000.00, 'CONFIRMED')
  , (203, 34, 8, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 44000.00, 'CONFIRMED')
  , (204, 41, 8, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 44000.00, 'CONFIRMED')
  , (205, 48, 9, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 16000.00, 'CANCELLED')
  , (206, 55, 9, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 16000.00, 'CONFIRMED')
  , (207, 62, 9, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 16000.00, 'CONFIRMED')
  , (208, 69, 10, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 24000.00, 'CONFIRMED')
  , (209, 76, 10, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 24000.00, 'CONFIRMED')
  , (210, 83, 10, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 24000.00, 'CANCELLED')
  , (211, 90, 11, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 40000.00, 'CONFIRMED')
  , (212, 97, 11, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 40000.00, 'CONFIRMED')
  , (213, 104, 11, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 40000.00, 'CONFIRMED')
  , (214, 4, 12, '2026-09-19 09:00:00', '2026-09-19 11:00:00', 60000.00, 'CONFIRMED')
  , (215, 11, 12, '2026-09-19 12:00:00', '2026-09-19 14:00:00', 60000.00, 'CANCELLED')
  , (216, 18, 12, '2026-09-19 15:00:00', '2026-09-19 17:00:00', 60000.00, 'CONFIRMED')
  , (217, 25, 1, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 20000.00, 'CONFIRMED')
  , (218, 32, 1, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 20000.00, 'CONFIRMED')
  , (219, 39, 1, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 20000.00, 'CONFIRMED')
  , (220, 46, 2, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 24000.00, 'CANCELLED')
  , (221, 53, 2, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 24000.00, 'CONFIRMED')
  , (222, 60, 2, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 24000.00, 'CONFIRMED')
  , (223, 67, 3, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 30000.00, 'CONFIRMED')
  , (224, 74, 3, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 30000.00, 'CONFIRMED')
  , (225, 81, 3, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 30000.00, 'CANCELLED')
  , (226, 88, 4, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 36000.00, 'CONFIRMED')
  , (227, 95, 4, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 36000.00, 'CONFIRMED')
  , (228, 102, 4, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 36000.00, 'CONFIRMED')
  , (229, 109, 5, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 22000.00, 'CONFIRMED')
  , (230, 9, 5, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 22000.00, 'CANCELLED')
  , (231, 16, 5, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 22000.00, 'CONFIRMED')
  , (232, 23, 6, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 26000.00, 'CONFIRMED')
  , (233, 30, 6, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 26000.00, 'CONFIRMED')
  , (234, 37, 6, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 26000.00, 'CONFIRMED')
  , (235, 44, 7, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 32000.00, 'CANCELLED')
  , (236, 51, 7, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 32000.00, 'CONFIRMED')
  , (237, 58, 7, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 32000.00, 'CONFIRMED')
  , (238, 65, 8, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 44000.00, 'CONFIRMED')
  , (239, 72, 8, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 44000.00, 'CONFIRMED')
  , (240, 79, 8, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 44000.00, 'CANCELLED')
  , (241, 86, 9, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 16000.00, 'CONFIRMED')
  , (242, 93, 9, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 16000.00, 'CONFIRMED')
  , (243, 100, 9, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 16000.00, 'CONFIRMED')
  , (244, 107, 10, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 24000.00, 'CONFIRMED')
  , (245, 7, 10, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 24000.00, 'CANCELLED')
  , (246, 14, 10, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 24000.00, 'CONFIRMED')
  , (247, 21, 11, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 40000.00, 'CONFIRMED')
  , (248, 28, 11, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 40000.00, 'CONFIRMED')
  , (249, 35, 11, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 40000.00, 'CONFIRMED')
  , (250, 42, 12, '2026-09-20 09:00:00', '2026-09-20 11:00:00', 60000.00, 'CANCELLED')
  , (251, 49, 12, '2026-09-20 12:00:00', '2026-09-20 14:00:00', 60000.00, 'CONFIRMED')
  , (252, 56, 12, '2026-09-20 15:00:00', '2026-09-20 17:00:00', 60000.00, 'CONFIRMED')
  , (253, 63, 1, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 20000.00, 'CONFIRMED')
  , (254, 70, 1, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 20000.00, 'CONFIRMED')
  , (255, 77, 1, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 20000.00, 'CANCELLED')
  , (256, 84, 2, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 24000.00, 'CONFIRMED')
  , (257, 91, 2, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 24000.00, 'CONFIRMED')
  , (258, 98, 2, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 24000.00, 'CONFIRMED')
  , (259, 105, 3, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 30000.00, 'CONFIRMED')
  , (260, 5, 3, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 30000.00, 'CANCELLED')
  , (261, 12, 3, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 30000.00, 'CONFIRMED')
  , (262, 19, 4, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 36000.00, 'CONFIRMED')
  , (263, 26, 4, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 36000.00, 'CONFIRMED')
  , (264, 33, 4, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 36000.00, 'CONFIRMED')
  , (265, 40, 5, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 22000.00, 'CANCELLED')
  , (266, 47, 5, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 22000.00, 'CONFIRMED')
  , (267, 54, 5, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 22000.00, 'CONFIRMED')
  , (268, 61, 6, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 26000.00, 'CONFIRMED')
  , (269, 68, 6, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 26000.00, 'CONFIRMED')
  , (270, 75, 6, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 26000.00, 'CANCELLED')
  , (271, 82, 7, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 32000.00, 'CONFIRMED')
  , (272, 89, 7, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 32000.00, 'CONFIRMED')
  , (273, 96, 7, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 32000.00, 'CONFIRMED')
  , (274, 103, 8, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 44000.00, 'CONFIRMED')
  , (275, 110, 8, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 44000.00, 'CANCELLED')
  , (276, 10, 8, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 44000.00, 'CONFIRMED')
  , (277, 17, 9, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 16000.00, 'CONFIRMED')
  , (278, 24, 9, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 16000.00, 'CONFIRMED')
  , (279, 31, 9, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 16000.00, 'CONFIRMED')
  , (280, 38, 10, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 24000.00, 'CANCELLED')
  , (281, 45, 10, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 24000.00, 'CONFIRMED')
  , (282, 52, 10, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 24000.00, 'CONFIRMED')
  , (283, 59, 11, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 40000.00, 'CONFIRMED')
  , (284, 66, 11, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 40000.00, 'CONFIRMED')
  , (285, 73, 11, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 40000.00, 'CANCELLED')
  , (286, 80, 12, '2026-09-21 09:00:00', '2026-09-21 11:00:00', 60000.00, 'CONFIRMED')
  , (287, 87, 12, '2026-09-21 12:00:00', '2026-09-21 14:00:00', 60000.00, 'CONFIRMED')
  , (288, 94, 12, '2026-09-21 15:00:00', '2026-09-21 17:00:00', 60000.00, 'CONFIRMED')
  , (289, 101, 1, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 20000.00, 'CONFIRMED')
  , (290, 108, 1, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 20000.00, 'CANCELLED')
  , (291, 8, 1, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 20000.00, 'CONFIRMED')
  , (292, 15, 2, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 24000.00, 'CONFIRMED')
  , (293, 22, 2, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 24000.00, 'CONFIRMED')
  , (294, 29, 2, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 24000.00, 'CONFIRMED')
  , (295, 36, 3, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 30000.00, 'CANCELLED')
  , (296, 43, 3, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 30000.00, 'CONFIRMED')
  , (297, 50, 3, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 30000.00, 'CONFIRMED')
  , (298, 57, 4, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 36000.00, 'CONFIRMED')
  , (299, 64, 4, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 36000.00, 'CONFIRMED')
  , (300, 71, 4, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 36000.00, 'CANCELLED')
  , (301, 78, 5, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 22000.00, 'CONFIRMED')
  , (302, 85, 5, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 22000.00, 'CONFIRMED')
  , (303, 92, 5, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 22000.00, 'CONFIRMED')
  , (304, 99, 6, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 26000.00, 'CONFIRMED')
  , (305, 106, 6, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 26000.00, 'CANCELLED')
  , (306, 6, 6, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 26000.00, 'CONFIRMED')
  , (307, 13, 7, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 32000.00, 'CONFIRMED')
  , (308, 20, 7, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 32000.00, 'CONFIRMED')
  , (309, 27, 7, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 32000.00, 'CONFIRMED')
  , (310, 34, 8, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 44000.00, 'CANCELLED')
  , (311, 41, 8, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 44000.00, 'CONFIRMED')
  , (312, 48, 8, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 44000.00, 'CONFIRMED')
  , (313, 55, 9, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 16000.00, 'CONFIRMED')
  , (314, 62, 9, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 16000.00, 'CONFIRMED')
  , (315, 69, 9, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 16000.00, 'CANCELLED')
  , (316, 76, 10, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 24000.00, 'CONFIRMED')
  , (317, 83, 10, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 24000.00, 'CONFIRMED')
  , (318, 90, 10, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 24000.00, 'CONFIRMED')
  , (319, 97, 11, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 40000.00, 'CONFIRMED')
  , (320, 104, 11, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 40000.00, 'CANCELLED')
  , (321, 4, 11, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 40000.00, 'CONFIRMED')
  , (322, 11, 12, '2026-09-22 09:00:00', '2026-09-22 11:00:00', 60000.00, 'CONFIRMED')
  , (323, 18, 12, '2026-09-22 12:00:00', '2026-09-22 14:00:00', 60000.00, 'CONFIRMED')
  , (324, 25, 12, '2026-09-22 15:00:00', '2026-09-22 17:00:00', 60000.00, 'CONFIRMED')
  , (325, 32, 1, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 20000.00, 'CANCELLED')
  , (326, 39, 1, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 20000.00, 'CONFIRMED')
  , (327, 46, 1, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 20000.00, 'CONFIRMED')
  , (328, 53, 2, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 24000.00, 'CONFIRMED')
  , (329, 60, 2, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 24000.00, 'CONFIRMED')
  , (330, 67, 2, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 24000.00, 'CANCELLED')
  , (331, 74, 3, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 30000.00, 'CONFIRMED')
  , (332, 81, 3, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 30000.00, 'CONFIRMED')
  , (333, 88, 3, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 30000.00, 'CONFIRMED')
  , (334, 95, 4, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 36000.00, 'CONFIRMED')
  , (335, 102, 4, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 36000.00, 'CANCELLED')
  , (336, 109, 4, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 36000.00, 'CONFIRMED')
  , (337, 9, 5, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 22000.00, 'CONFIRMED')
  , (338, 16, 5, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 22000.00, 'CONFIRMED')
  , (339, 23, 5, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 22000.00, 'CONFIRMED')
  , (340, 30, 6, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 26000.00, 'CANCELLED')
  , (341, 37, 6, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 26000.00, 'CONFIRMED')
  , (342, 44, 6, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 26000.00, 'CONFIRMED')
  , (343, 51, 7, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 32000.00, 'CONFIRMED')
  , (344, 58, 7, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 32000.00, 'CONFIRMED')
  , (345, 65, 7, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 32000.00, 'CANCELLED')
  , (346, 72, 8, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 44000.00, 'CONFIRMED')
  , (347, 79, 8, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 44000.00, 'CONFIRMED')
  , (348, 86, 8, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 44000.00, 'CONFIRMED')
  , (349, 93, 9, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 16000.00, 'CONFIRMED')
  , (350, 100, 9, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 16000.00, 'CANCELLED')
  , (351, 107, 9, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 16000.00, 'CONFIRMED')
  , (352, 7, 10, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 24000.00, 'CONFIRMED')
  , (353, 14, 10, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 24000.00, 'CONFIRMED')
  , (354, 21, 10, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 24000.00, 'CONFIRMED')
  , (355, 28, 11, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 40000.00, 'CANCELLED')
  , (356, 35, 11, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 40000.00, 'CONFIRMED')
  , (357, 42, 11, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 40000.00, 'CONFIRMED')
  , (358, 49, 12, '2026-09-23 09:00:00', '2026-09-23 11:00:00', 60000.00, 'CONFIRMED')
  , (359, 56, 12, '2026-09-23 12:00:00', '2026-09-23 14:00:00', 60000.00, 'CONFIRMED')
  , (360, 63, 12, '2026-09-23 15:00:00', '2026-09-23 17:00:00', 60000.00, 'CANCELLED');

-- 4. 환불 데이터
-- 취소된 예약마다 환불 요청을 한 건씩 생성합니다.
INSERT INTO refund (
    refund_id
  , reservation_id
  , status
) VALUES
    (1, 5, 'REQUESTED')
  , (2, 10, 'APPROVED')
  , (3, 15, 'REJECTED')
  , (4, 20, 'REQUESTED')
  , (5, 25, 'APPROVED')
  , (6, 30, 'REJECTED')
  , (7, 35, 'REQUESTED')
  , (8, 40, 'APPROVED')
  , (9, 45, 'REJECTED')
  , (10, 50, 'REQUESTED')
  , (11, 55, 'APPROVED')
  , (12, 60, 'REJECTED')
  , (13, 65, 'REQUESTED')
  , (14, 70, 'APPROVED')
  , (15, 75, 'REJECTED')
  , (16, 80, 'REQUESTED')
  , (17, 85, 'APPROVED')
  , (18, 90, 'REJECTED')
  , (19, 95, 'REQUESTED')
  , (20, 100, 'APPROVED')
  , (21, 105, 'REJECTED')
  , (22, 110, 'REQUESTED')
  , (23, 115, 'APPROVED')
  , (24, 120, 'REJECTED')
  , (25, 125, 'REQUESTED')
  , (26, 130, 'APPROVED')
  , (27, 135, 'REJECTED')
  , (28, 140, 'REQUESTED')
  , (29, 145, 'APPROVED')
  , (30, 150, 'REJECTED')
  , (31, 155, 'REQUESTED')
  , (32, 160, 'APPROVED')
  , (33, 165, 'REJECTED')
  , (34, 170, 'REQUESTED')
  , (35, 175, 'APPROVED')
  , (36, 180, 'REJECTED')
  , (37, 185, 'REQUESTED')
  , (38, 190, 'APPROVED')
  , (39, 195, 'REJECTED')
  , (40, 200, 'REQUESTED')
  , (41, 205, 'APPROVED')
  , (42, 210, 'REJECTED')
  , (43, 215, 'REQUESTED')
  , (44, 220, 'APPROVED')
  , (45, 225, 'REJECTED')
  , (46, 230, 'REQUESTED')
  , (47, 235, 'APPROVED')
  , (48, 240, 'REJECTED')
  , (49, 245, 'REQUESTED')
  , (50, 250, 'APPROVED')
  , (51, 255, 'REJECTED')
  , (52, 260, 'REQUESTED')
  , (53, 265, 'APPROVED')
  , (54, 270, 'REJECTED')
  , (55, 275, 'REQUESTED')
  , (56, 280, 'APPROVED')
  , (57, 285, 'REJECTED')
  , (58, 290, 'REQUESTED')
  , (59, 295, 'APPROVED')
  , (60, 300, 'REJECTED')
  , (61, 305, 'REQUESTED')
  , (62, 310, 'APPROVED')
  , (63, 315, 'REJECTED')
  , (64, 320, 'REQUESTED')
  , (65, 325, 'APPROVED')
  , (66, 330, 'REJECTED')
  , (67, 335, 'REQUESTED')
  , (68, 340, 'APPROVED')
  , (69, 345, 'REJECTED')
  , (70, 350, 'REQUESTED')
  , (71, 355, 'APPROVED')
  , (72, 360, 'REJECTED');

COMMIT;

-- 5. 데이터 건수 확인
SELECT 'users' AS table_name, COUNT(*) AS row_count FROM users
UNION ALL
SELECT 'study_room', COUNT(*) FROM study_room
UNION ALL
SELECT 'reservation', COUNT(*) FROM reservation
UNION ALL
SELECT 'refund', COUNT(*) FROM refund;

-- 6. 취소되지 않은 예약에 환불이 연결되었는지 확인: 결과 0건이어야 합니다.
SELECT f.refund_id
     , f.reservation_id
     , r.status AS reservation_status
FROM refund AS f
JOIN reservation AS r
  ON r.reservation_id = f.reservation_id
WHERE r.status <> 'CANCELLED';

-- 7. 환불이 없는 취소 예약 확인: 결과 0건이어야 합니다.
SELECT r.reservation_id
FROM reservation AS r
LEFT JOIN refund AS f
  ON f.reservation_id = r.reservation_id
WHERE r.status = 'CANCELLED'
  AND f.refund_id IS NULL;

-- 8. 확정 예약 시간 중복 확인: 결과 0건이어야 합니다.
SELECT r1.reservation_id AS reservation_id_1
     , r2.reservation_id AS reservation_id_2
     , r1.room_id
FROM reservation AS r1
JOIN reservation AS r2
  ON r1.room_id = r2.room_id
  AND r1.reservation_id < r2.reservation_id
  AND r1.start_time < r2.end_time
  AND r1.end_time > r2.start_time
WHERE r1.status = 'CONFIRMED'
  AND r2.status = 'CONFIRMED';

```
</details>

---

## 11. 서비스 계층에서 보장할 상태 규칙

| 대상 | 상태 규칙 |
| --- | --- |
| 회원 | `ACTIVE → WITHDRAWN`만 허용 |
| 예약 | `CONFIRMED → CANCELLED`만 허용 |
| 취소된 예약 | 환불 요청 한 건이 존재해야 함 |
| 환불 | `REQUESTED → APPROVED` 또는 `REQUESTED → REJECTED`만 허용 |

---

## 12. 설계 완료 조건

- 네 개 테이블의 컬럼, 데이터 타입과 제약조건이 정의되어야 합니다.
- 회원 상태는 `ACTIVE`, `WITHDRAWN`만 사용해야 합니다.
- 스터디룸 테이블에 상태 또는 삭제 관련 컬럼이 없어야 합니다.
- 모든 테이블에 감사 컬럼이 없어야 합니다.
- 환불 테이블에 처리 관리자 및 처리 일시 컬럼이 없어야 합니다.
- 회원, 스터디룸, 예약과 환불의 관계가 1과 N만으로 표현되어야 합니다.
- 비밀번호 저장 컬럼이 `password_hash`로 정의되어야 합니다.
- 예약 한 건당 환불 요청 한 건을 UNIQUE 제약조건으로 보장해야 합니다.
- 예약 동시성 제어의 잠금 대상, 처리 순서와 중복 판단식이 정의되어야 합니다.
- 예약 취소와 환불 요청 생성의 트랜잭션 범위 및 Rollback 조건이 정의되어야 합니다.
- 감사 컬럼을 사용하지 않는 인덱스가 정의되어야 합니다.
