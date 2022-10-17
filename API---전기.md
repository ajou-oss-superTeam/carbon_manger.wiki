1. 이미지 - 전기 (프론트 → 서버) 
    - POST
    - /api/image/electricity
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
                    "id" : "Long",
                    "demandCharge" : "Integer", // 기본요금
                    "energyCharge" : "Integer", // 전력량요금
                    "environmentCharge" : "Integer", // 기후환경요금
                    "fuelAdjustmentRate" : "Integer", // 연료비조정액
                    "elecChargeSum" : "Integer", // 전기요금계
                    "vat" : "Integer", // 부가가치세
                    "elecFund" : "Integer", // 전력기금
                    "roundDown" : "Integer", // 월단위절사
                    "totalbyCurrMonth" : "Integer", // 당월요금계
                    "tvSubscriptionFee" : "Integer", // TV 수신료
                    "currMonthUsage" : "Integer", // 당월 사용량
                    "preMonthUsage" : "Integer", // 전월 사용량
                    "lastYearUsage" : "Integer", // 전년동월 사용량
            		"totalPrice" : "Integer", // 총전기요금
            		"created_date" : "date", 
            		"modified_date": "date"
            	    }, 
            	"message": "전기 고지서 데이터 인식 및 저장 성공",
                "error": null
            }
            ```
            
    
2. 이미지 인식 후 유저가 값 수정하기
    1. id 추가, 날짜는 수정 안한대서 제거함
    - PUT
    - /api/image/electricity/{electricityId}/edit
        - Request
            
            ```json
            {
                "id" : "Long",
                "demandCharge" : "Integer", // 기본요금
                "energyCharge" : "Integer", // 전력량요금
                "environmentCharge" : "Integer", // 기후환경요금
                "fuelAdjustmentRate" : "Integer", // 연료비조정액
                "elecChargeSum" : "Integer", // 전기요금계
                "vat" : "Integer", // 부가가치세
                "elecFund" : "Integer", // 전력기금
                "roundDown" : "Integer", // 월단위절사
                "totalbyCurrMonth" : "Integer", // 당월요금계
                "tvSubscriptionFee" : "Integer", // TV 수신료
                "currMonthUsage" : "Integer", // 당월 사용량
                "preMonthUsage" : "Integer", // 전월 사용량
                "lastYearUsage" : "Integer" // 전년동월 사용량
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
    - /api/image/electricity/input
        - Request
            
            ```json
            {

            	"email": "String",
            	"year" : "Integer",
            	"month" : "Integer",
            	"demandCharge" : "Integer", // 기본요금
                "energyCharge" : "Integer", // 전력량요금
                "environmentCharge" : "Integer", // 기후환경요금
                "fuelAdjustmentRate" : "Integer", // 연료비조정액
                "elecChargeSum" : "Integer", // 전기요금계
                "vat" : "Integer", // 부가가치세
                "elecFund" : "Integer", // 전력기금
                "roundDown" : "Integer", // 월단위절사
                "totalbyCurrMonth" : "Integer", // 당월요금계
                "tvSubscriptionFee" : "Integer", // TV 수신료
                "currMonthUsage" : "Integer", // 당월 사용량
                "preMonthUsage" : "Integer", // 전월 사용량
                "lastYearUsage" : "Integer" // 전년동월 사용량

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