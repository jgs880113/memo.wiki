CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    product_id INT
) WITH "template=partitioned, backups=1";

gnite는 분산 데이터베이스라서, 정렬할 데이터가 여러 노드에 걸쳐 저장될 수 있어.
이 경우 ORDER BY 실행 시 노드 간 데이터 이동이 발생하여 성능이 저하될 수 있음.

🔹 해결 방법: 정렬 컬럼을 파티셔닝 키로 설정
sql
복사
편집
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    A VARCHAR,
    B VARCHAR,
    C VARCHAR
) WITH "template=partitioned, backups=1, affinityKey=A";
✔ 파티셔닝 키(affinityKey)를 A로 설정하면, 같은 A 값이 동일한 노드에 저장됨 → 정렬 성능 향상
✔ JOIN 성능도 개선될 수 있음


✅ 5. LIMIT과 OFFSET 최적화
ORDER BY가 느려지는 또 다른 원인은 OFFSET을 크게 사용할 경우야.
OFFSET을 줄이고, WHERE 조건을 추가하면 성능이 향상될 수 있어.

🔹 비효율적인 방식 (느림)
sql
복사
편집
SELECT * FROM orders ORDER BY A DESC, B DESC, C DESC LIMIT 10 OFFSET 100000;
✔ OFFSET이 크면, Ignite가 100,000개의 데이터를 먼저 가져온 후 10개를 반환 → 비효율적

🔹 효율적인 방식 (빠름)
sql
복사
편집
SELECT * FROM orders 
WHERE A <= (SELECT A FROM orders ORDER BY A DESC LIMIT 1 OFFSET 100000)
ORDER BY A DESC, B DESC, C DESC LIMIT 10;
✔ 이 방식은 OFFSET을 피하고, 필요한 데이터만 가져오기 때문에 성능이 향상됨!

🔥 5. Ignite SQL Engine 성능 최적화 옵션 활용
Apache Ignite는 쿼리 실행을 최적화하는 여러 가지 설정을 제공해.
다음 설정을 추가하면 ORDER BY 속도가 개선될 가능성이 있음.

✅ 1. queryParallelism 설정

sql
복사
편집
WITH "queryParallelism=4"
✔ queryParallelism 값을 2~4 정도로 설정하면, 쿼리를 병렬 실행하여 성능 향상 가능

✅ 2. distributedJoins 활성화 → 분산 환경에서 성능 최적화

sql
복사
편집
SELECT * FROM orders 
ORDER BY A DESC, B DESC, C DESC 
LIMIT 10 
SET ENABLE_DISTRIBUTED_JOINS=TRUE;
✔ Ignite가 데이터를 분산 처리할 때 더 최적화된 방식으로 정렬을 수행

