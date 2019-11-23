# 소개

# 주요 함수

## read_html()
html파일이나 URL에서 데이터를 가져온다. Rvest를 쓰려면 이것에서 시작.

### 용법
> x <- read_html("http://...")
> x <- read_html("http://...", encoding='utf-8')

## guess_encoding()
read_html() 결과의 인코딩을 추측한다. 대부분 utf-8임.

## html_nodes()
parsed된 페이지에서 nodes들을 추출한다. 해당되는 것들을 모두 돌아가면서 찾는다. html_node와 함께 node를 순환하기 위해 필요하다.

## html_node()

## html_table()

## html_text()

## html_attrs()

## html_attr()

