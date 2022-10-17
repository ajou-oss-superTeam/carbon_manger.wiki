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
                     accumulatedMonthUsage: "Integer",
                     previousMonthUsage: "Integer",
                     checkedUsage: "Integer",
                     currentMonthUsage: "Integer",
                     unitEnergy: "Integer",
                     usedEnergy: "Integer"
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
                 accumulatedMonthUsage: "Integer",
                 previousMonthUsage: "Integer",
                 checkedUsage: "Integer",
                 currentMonthUsage: "Integer",
                 unitEnergy: "Integer",
                 usedEnergy: "Integer"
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
                 accumulatedMonthUsage: "Integer",
                 previousMonthUsage: "Integer",
                 checkedUsage: "Integer",
                 currentMonthUsage: "Integer",
                 unitEnergy: "Integer",
                 usedEnergy: "Integer"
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