#pandas 패키지 import
import pandas as pd

#엑셀 파일 읽기
df = pd.read_excel('./메시지.xlsx ')

# itterrows는 df로 부터 row들을 가져 옮
# 파일 read시 파일 경로만 파라메터로 넘길 경우 , 첫번째 열을 컬럼명 열로 사용함
for i, row in df.iterrows():
    print(i, row['이름'])           # ''이름' 컬럼 출력
    print(i, row['메시지'])  


# 전체 rows가 아닌 앞에서 부터 2개만 가져 오고 싶을 경우
for i, row in df.head(2).iterrows():
