1. 이미지 - 가스 (프론트 → 서버) 
    - POST
    - /api/image/gas
        - Request
            
            ```json
            {
                // "content-type": "multipart/form-data"
            	"email": String
            	"year" : Integer,
            	"month" : Integer,
            	"image": file
            }
            ```
            
        - Response
            
            ```json
            {
            	"success": "Boolean",
            	"data" : {
                     "accumulatedMonthUsage": "Integer", // 당월지침
                     "previousMonthUsage": "Integer", // 전월지침
                     "checkedUsage": "Integer", // 검침량
                     "currentMonthUsage": "Integer", // 당월 사용량
                     "unitEnergy": "Integer", // 단위 열량
                     "usedEnergy": "Integer" // 사용 열량
            	}, 
            	"message": "전기 고지서 데이터 인식 및 저장 성공",
                "error": null
            }
            ```
            
    
2. 이미지 인식 후 유저가 값 수정하기
    1. id 추가, 날짜는 수정 안한대서 제거함
    - PUT
    - /api/image/gas/{gasId}/edit
        - Request
            
            ```json
            {
                 "accumulatedMonthUsage": "Integer", // 당월지침
                 "previousMonthUsage": "Integer", // 전월지침
                 "checkedUsage": "Integer", // 검침량
                 "currentMonthUsage": "Integer", // 당월 사용량
                 "unitEnergy": "Integer", // 단위 열량
                 "usedEnergy": "Integer" // 사용 열량
            }
            ```
            
    - Response
        - Response
            
            ```json
            {
                "success": true,
                "data": null,
                "message": "전기 고지서 데이터 사용자 수정 완료",
                "error": null
            }
            ```
            
    
3. 이미지 인식 없이 직접 입력하기
    - POST
    - /api/image/gas/input
        - Request
            
            ```json
            {
                 "accumulatedMonthUsage": "Integer", // 당월지침
                 "previousMonthUsage": "Integer", // 전월지침
                 "checkedUsage": "Integer", // 검침량
                 "currentMonthUsage": "Integer", // 당월 사용량
                 "unitEnergy": "Integer", // 단위 열량
                 "usedEnergy": "Integer" // 사용 열량
            }
            ```
            
        - Response
            
            ```json
            {
                "success": true,
                "data": null,
                "message": "사용자 데이터 직접 입력 성공",
                "error": null
            }
            ```