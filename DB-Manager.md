# DB

## Schema

Table name = categories

CODE = TEXT PRIMARY_KEY  // 카테고리 코드

NAME = TEXT // 카테고리 코드에 맵핑되는 이름


## Android

`DBManager` 클래스는 DB를 관리합니다.

 `SQLite` DB를 이용하고 있습니다.

`void copyCategoriesDB(Context context)` 함수는 `categories`db가 없다면 복사합니다.

> 별도의 최초 접속 확인 여부가 필요 없습니다.
>
> 내부적으로 검사 후 복사를 할지 안할지 결정하기 때문입니다.



`Map<String, String> getCategories()` 함수는 `Categories` DB내의 모든 내용을 `Map`으로 나타냅니다.

`Key = CategoryCode`, `Value = CategoryName`

`String getCategoryName(String categoryCode)` 함수는 카테고리 코드에 맞는 이름을 나타냅니다.

**params**

- categoryCode
  카테고리코드

**return**

카테고리 이름