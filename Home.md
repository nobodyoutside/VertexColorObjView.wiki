# 중점

getVertColor 는 작업할때 사용하는 버텍스 칼라 값이 아니나고 여러 값을 합친 값에 가깝다? 원하는 버택스 칼라 값이 나오지 않는다.

[원url](https://duckduckgo.com/?q=Vertex+Color+%EC%B6%94%EC%B6%9C%ED%95%98%EA%B8%B0&t=ffcm&atb=v192-1&ia=web)
 # Vertex Color값은 그냥 GetVertColor함수로는 가져 올수가 없고 지접 메시에서 찾아와야 된다..

fn getVertColorUseVert obj vert_index =
(
vert = meshop.getFacesUsingVert obj vert_index
v = (vert as array)[1]
vn = getface obj v

vnA = #(vn.x, vn.y, vn.z)
num = finditem vnA vert_index

vcFace = getVCFace obj v
getVertColor obj vcFace[num]
)


getVertColorUseVert $ 21 -- 21 vertex 에 vertex color 를 알아낸다 
