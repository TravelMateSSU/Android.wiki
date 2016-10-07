# TourAPI 

## Android

`TourAPIManager` 클래스는 투어 API를 사용할 수 있는 클래스입니다.

> 사용하기에 앞서 TourAPIManager 클래스를 사용하는 class는 반드시 TourAPIHandler를 상속받아야 합니다.



`func querySearchByKeyword(String keyword)`  함수는 관광지를 키워드로 검색합니다. 

**params** 

- keyword
  검색할 키워드



**return**

직접적인 리턴값은 없지만 `TourAPIHandler`의 `searchByKeyword(List<Tourist> touristList)`를 통해 키워드를 가진 관광지 리스트를 넘겨줍니다.

쿼리에 실패했을 경우 `TourAPIHandler`의 `searchByKeywordFailed()`함수가 호출되게 됩니다.



`func querySearchById(Tourist tourist)`  함수는 관광지 상세정보를 고유 Id로 검색합니다.

**params** 

- tourist
  검색할 관광지 정보가 담긴 객체
  `.contentId`, `.contentTypeId` 속성 값만 들어있으면 됩니다. 



**return**

직접적인 리턴값은 없지만 `TourAPIHandler`의 `searchById(Tourist tourist)`를 통해 키워드를 가진 관광지를 넘겨줍니다.

쿼리에 실패했을 경우 `TourAPIHandler`의 `searchByIdFailed()`함수가 호출되게 됩니다.