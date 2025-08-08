본 문서는 M-CMP프로젝트에서 비용데이터를 가져오기 위한 방법을 설명합니다.

> 참고: AWS에서 MSP(Managed Service Provider)를 통해 관리되는 계정에서 CUR(Cost and Usage Report) 또는 Data Exports를 내려받으려면, payer(admin) 계정에서 적절한 권한을 부여받아야 합니다. payer(admin) 권한을 가진 계정에서 권한을 IAM 정책이나 SCP 등을 통해 명시적으로 부여하지 않으면 CUR 내보내기 기능을 수행하기 어렵습니다. (일반적으로 MSP는 이를 허용하지 않습니다.)

# AWS 비용 수집

해당 과정을 수행하기 위해서는 CUR데이터 추출과, 추출된 데이터에 대하여 수집하는 과정이 필요로 합니다.

## CUR 데이터 추출하기
AWS의 비용을 보기 위해서는 CUR(Cost Usage Report)이라는 데이터가 필요합니다.
해당 데이터를 추출하기 위해서는 다음과 같은 설정을 진행합니다.

### 1. 비용 조회정책 연결 확인 및 부여
CUR 데이터 내보내기를 수행할 사용자는 **AWSCostAndUsageReportAutomationPolicy** 정책이 필요합니다.
정책이 없다면 **AWSCostAndUsageReportAutomationPolicy** 정책을 사용자에게 부여해야 합니다.

#### 1.1 사용자(IAM 유저)에게 정책을 부여하기
해당 과정은 admin 권한을 가진 계정을 통해 역할을 수행할 계정에 권한을 부여해야합니다.
권한을 수행할 IAM 계정이 준비되어있어야 합니다.

#### 1.1.1 **AWSCostAndUsageReportAutomationPolicy** 부여
IAM > 정책 페이지로 이동해서 검색창에 **AWSCostAndUsageReportAutomationPolicy** 를 입력합니다.
<img width="1474" height="409" alt="iam정책 1" src="https://github.com/user-attachments/assets/f3dec0a4-078b-49ba-a36b-4a0925521748" />

해당 정책을 클릭하여 상세로 진입한 뒤, 연결된 엔터티 탭에서 연결 버튼을 클릭합니다.
<img width="1489" height="640" alt="iam 정책2" src="https://github.com/user-attachments/assets/22cc18db-11a5-4fb9-b2ec-59a30a2c15d2" />

정책을 부여할 IAM 사용자를 선택한 뒤 하단의 정책 연결을 선택합니다.

#### 1.1.2 **AmazonS3FullAccess** 정책 부여
IAM > 정책 페이지로 이동하여 **AmazonS3FullAccess**를 검색 및 선택합니다.
연결된 엔터티 탭에서 연결버튼을 클릭한 뒤 정책을 부여할 IAM 사용자 선택하여 정책연결을 선택합니다.
상단의 1.1.1 과정과 유사합니다.

#### 1.1.3 CUR 권한 부여하기
IAM > 사용자 > {CUR 데이터 내보내기를 수행할 사용자} 페이지로 이동합니다.

권한 탭에서 인라인 정책 생성을 클릭합니다.
<img width="1587" height="630" alt="iam3번" src="https://github.com/user-attachments/assets/f65e5fa4-13de-4b1f-b217-e32c83b87105" />

JSON 버튼을 클릭하여 아래 제공된 cur 관련 권한을 입력합니다.
<img width="1546" height="447" alt="iam4" src="https://github.com/user-attachments/assets/c1297d1d-1c1c-4c99-a732-b5ae18d3f834" />
```
 		{
            "Effect": "Allow",
            "Action": [
                "cur:PutReportDefinition",
                "cur:DeleteReportDefinition",
                "cur:DescribeReportDefinitions"
            ],
            "Resource": "arn:aws:cur:*:*:definition/*"
        }
```

이후 정책명을 설정하고 정책생성을 완료합니다. 
본 가이드에서는 create_data_export라고 명명했지만, 유저 편의에 따라 변경 가능합니다.

#### 1.2 비용 조회 정책 연결 확인
IAM > 사용자 > {CUR 데이터 내보내기를 수행할 사용자} 페이지로 이동합니다.
<img width="1556" height="367" alt="iam5" src="https://github.com/user-attachments/assets/0ac961bc-111c-456b-aaff-ed6f39ac6adf" />


권한 탭에서 권한 정책에 **1.1.1/AWSCostAndUsageReportAutomationPolicy** 정책, **1.1.2/S3** 정책, **1.1.3/create_data_export**권한이 있는지 확인합니다.
권한이 없다면, 상기 과정을 다시 확인하시거나, 검색을 통해 권한 추가를 해주세요

### 2. AWS CUR 데이터 export 생성
##### csp console에서의 경로 Management Console > 결제 및 비용 관리 (Billing and Cost management) > 비용 및 사용량 보고서 (레거시 페이지)
<img width="1054" height="871" alt="iam6" src="https://github.com/user-attachments/assets/46ff5167-65d8-4aa3-bd54-270965e92d9c" />

#### 2.1 보고서 & S3 버킷 생성
AWS의 CUR 데이터는 최초에 payer 계정의 S3버킷에 생성됩니다. 본 과정은 raw데이터 생성에 대한 설명입니다.
S3에 저장되는 CUR보고서는 다음과 같은 폴더 및 명명규칙을 가집니다. 참고하시어 아래 설명을 확인 바랍니다.
```
s3://{s3버킷명}/{prefix명}/{report명}/{cur데이터 생성 기간}/{cur데이터 생성 명}.csv.gz(설정에 따라 압축은 상이합니다)
```
report명, prefix명 등은 사용자에 따라 변경할 수 있습니다.
다만 추후 설정에 영향이 있으니, 가이드를 충분히 숙지 후 변경하시기 바랍니다.
아래 가이드부터는 sample데이터로 명명규칙을 지정했습니다. 

#### 2.1.1 보고서 세부 정보 지정
보고서 이름 : MCMP-CostOpti
추가 콘텐츠 : ✅‘리소스 ID 포함’ 선택, ✅‘비용 할당 데이터 분할’ 선택 (각 개별 리소스의 ID를 포함하도록 설정합니다.)

#### 2.1.2 전송옵션 설정
‘S3 버킷 구성’ 단계에서 ‘구성’을 선택하여 기존 버킷을 선택하거나, (기존 버킷이 없을 경우) 새로운 버킷을 생성합니다.  
<img width="1055" height="332" alt="iam7" src="https://github.com/user-attachments/assets/8f95cf3c-ea1d-4413-a111-27d3b76653ed" />

본 가이드에서는 생성하는 방식으로 가이드 합니다

 > 버킷 생성
  - S3 버킷 이름 : mcmp-costopti-curbucket-new
  - 리전 : 서울
<img width="672" height="853" alt="iam8" src="https://github.com/user-attachments/assets/f3a06ce6-6986-484a-8b72-57d0608c7e23" />
  
  - 경로 접두사(prefix) : mcmp-costopti
  - 데이터 시간 세부 수준 : ✅ 매일
  - 보고서 버전 관리 : ✅ 새 보고서 버전 생성
  - 압축 유형 : GZIP

 > 검토 및 생성

### 3. S3 정보 등록하기
MCMP Cost Management 애플리케이션에서 비용을 수집하기 위해 앞서 CUR 데이터 내보내기를 생성하며 만든 S3 정보를 M-CMP CostOpti 서비스에 등록해야 합니다.
현재까지 생성된 정보 중
 - S3버킷명
 - prefix명
 - Report명

세가지를 잘 기록해 두신 후 다음 절차를 진행합니다.


## IAM 사용자 및 역할 생성(S3에서 MCMP쪽으로 데이터 이관 관련 작업)

### 1. IAM User 생성 및 Access key 발급
#### 1-1. IAM 정책(Policy) 생성 : (console의 페이지 경로) Management Console > IAM > 정책 (Policy) > 정책 생성 (Create a policy)
  > 1단계 권한 지정
    - 방법 1: 정책 편집기 
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "sts:AssumeRole",
            "Resource": "*"
        }
    ]
}
```

   - 방법 2: 서비스 선택 
     - 서비스 : STS
     - 작업 허용됨 > 쓰기 > ✅ AssumeRole
     - 리소스 : ✅ 모두
<img width="1504" height="714" alt="cur1" src="https://github.com/user-attachments/assets/b43e8528-58bd-46b4-9bde-c7d39b6e2067" />

  > 2단계 검토 및 생성 > 정책 생성
    - 정책 명 : assume-role-policy

#### 1-2. IAM 사용자(User) 생성 : (console의 페이지 경로) Management Console > IAM > 사용자 (User) > 사용자 생성

  > **1단계 : 사용자 세부 정보 지정**
    - 사용자 이름 : cur-user
    - ‘AWS Management Console에 대한 사용자 액세스 권한 제공’ **미지정**
        
        ( ⚠️해당 사용자는 콘솔 로그인 접근이 필요하지 않으므로 선택하지 않습니다.)
        
  > **2단계 : 권한 설정**
    - 권한 옵션 : ‘직접 정책 연결’ 선택
    - 권한 정책 : ‘assume-role-policy ’ 검색  후 선택  > 다음

  > 3단계 : 검토 및 생성
    - 사용자 이름과 권한 확인 후 ‘사용자 생성’ 선택

#### 1-3. Access key 발급 : (console의 페이지 경로) Management Console > IAM > 사용자 (User) > cur-user 사용자 선택
  - ‘보안 자격 증명’ 탭 > ‘액세스 키’ > 액세스 키 만들기 선택
<img width="1562" height="666" alt="cur2" src="https://github.com/user-attachments/assets/5ae93a7b-08dd-4f10-875e-1cb9843b5e84" />

 > 1단계 : 액세스키 모범 사례 및 대안
    - ‘기타’ 선택  >  다음
 > 2단계 : 설명 태그 설정  >  액세스 키 만들기
<img width="1228" height="566" alt="cur3" src="https://github.com/user-attachments/assets/333f3a5d-642d-416a-a2f5-e4425ada2ea1" />

##### **만들어진 Access key와 Secret Access key는 꼭 별도로 저장하여 잃어버리지 않도록 합니다. (⚠️ 한 번 만들어진 Access key와 Secret Access key는 재확인/재발급이 불가합니다)**

### 2. 역할(Role) 생성 : 배치 프로그램에 사용될 사용자가 임시적으로 사용할 수 있는 역할을 생성합니다.
#### 2-1. 역할 (Role) 생성 : (console의 페이지 경로) Management Console > IAM > 역할 (Role) > 역할 생성 (Create a role)

- 1단계 : 신뢰할 수 있는 엔터티 선택
    - 신뢰할 수 있는 엔터티 유형 : AWS 계
    - 사용 사례 : S3

- 2단계 : 권한 추가
    - ‘S3readonlyaccess’ 검색 후 선택

- 3단계 : 이름 지정, 검토 및 생성
    - 역할 이름 : s3-assume-role  > 역할 생성


### 3. CostOpti 서비스 수정 및 재기동
#### 3-1. ARN에 대해 DB적재
지금까지 생성한 Role 및 버킷 정보를 DB테이블에 적재 합니다.
DB접속 정보는 host:3307 이며, id/password는 환경설정을 참조합니다.

insert 쿼리 문은 다음과 같습니다
```
INSERT INTO temp_cmp_user_role_arn (mcmp_user_id, csp, bucket_nm, role_arn)
VALUES ('mcmpcostopti', 'AWS', '{S3 버킷명}', '{생성된 ARN}');
```

지금까지 가이드대로 수행했을때, 추가해야 되는 정보에 대한 예시 입니다.
```
INSERT INTO temp_cmp_user_role_arn (mcmp_user_id, csp, bucket_nm, role_arn)
VALUES ('mcmpcostopti', 'AWS', 'mcmp-costopti-curbucket-new', 'arn:aws:iam::{aws account id}:role/s3-assume-role');
```

#### 3-2. .env 파일 수정
admin-cli에서 config를 수정합니다.
수정경로는 clone된 admin-cli를 기준으로 ./mc-admin-cli/conf/docker/.env 입니다
<img width="805" height="149" alt="cur4" src="https://github.com/user-attachments/assets/d3a9deb9-54f5-409e-bcc4-c8b40ed17fee" />

- AWS_CUR_EXPORT_NAME = {report명}
- AWS_CUR_EXPORT_PATH_PREFIX = {prefix명}
- AWS_ACCESS_KEY_ID = {IAM 사용자 생성 중 1-3 단계에서 생성한 Accesskey}
- AWS_SECRET_ACCESS_KEY = {IAM 사용자 생성 중 1-3 단계에서 생성한 Secretkey}

이후 mc-cost-optimizer-cost-collector 서비스를 재기동 해줍니다.


