- gadm36_AUS.gpkg 다운 받고, 내용 보기  
- 이 자료의 투영 정보 확인하기  
- EPSG 코드로 CRS 설정하기  
- 다른 CRS로 재투영하기  
- WorldClim data 다운받기  
- 1월부터 12월까지의 평균 온도 자료 R로 불러들이기  
- raster stack하기  
- 호주의 주요도시 위치 및 이름 설정하기  
- raster::extract() 함수로 주요도시의 매월 평균온도 추출하기

**1. 파일 다운로드 받은 후, 호주지역 좌표를 추출하기**  
<img width="960" alt="3" src="https://user-images.githubusercontent.com/112861502/193579368-168a2292-acf5-4081-bbd6-2f163aa9e53f.png">  

**2. proj4 문자열을 추출하기**  
<img width="960" alt="4" src="https://user-images.githubusercontent.com/112861502/193579537-ca3c5f88-1901-4d8f-88c6-55f485d3d400.png">  

**3. EPSG코드를 활용해 좌표 찾아내기**  
<img width="960" alt="5" src="https://user-images.githubusercontent.com/112861502/193579817-1dcbc52e-cde1-48e6-bc7e-1856d5e8d331.png">  

**4. 공간 데이터를 재투영하기**  
<img width="960" alt="6" src="https://user-images.githubusercontent.com/112861502/193579988-31cf4630-7b78-4fa4-9463-ec60c7fc1e78.png">  

**5. worldclimb data에서 호주의 평균 기온 자료 다운받기**  
<img width="960" alt="8" src="https://user-images.githubusercontent.com/112861502/193580273-50e858ce-2d9e-4fd9-963c-fc6e05b35422.png">  

**6. 여려 파일들 중에서 tif 파일들만 추출하기**  
<img width="960" alt="9" src="https://user-images.githubusercontent.com/112861502/193580750-7975f081-d9de-45d1-ad70-e808a984adf0.png">  

<img width="960" alt="10" src="https://user-images.githubusercontent.com/112861502/193580803-973f7080-f8a0-4b8e-874d-9c1cf837f1eb.png">  

**7. 모든 데이터를 래스터 스택에 직접 로드하기**  
<img width="960" alt="11" src="https://user-images.githubusercontent.com/112861502/193581034-13465aac-736c-4584-9dbf-da008051b5ac.png">  

**8. 스택 내에서 레이어 이름 바꿔보기**  
<img width="958" alt="13" src="https://user-images.githubusercontent.com/112861502/193581293-e2ee0096-8d31-4102-bf9d-cf432c2a6e49.png">  

**9. 호주의 주요도시 위치 및 이름 설정하고 주요도시의 매월 평균온도 추출하기**  
<img width="960" alt="15" src="https://user-images.githubusercontent.com/112861502/193581588-dd9da05b-52c6-4479-a395-0e3d11aee99d.png">  
<img width="960" alt="16" src="https://user-images.githubusercontent.com/112861502/193581634-49c4b5ca-7933-461c-b231-65776044ee54.png">  