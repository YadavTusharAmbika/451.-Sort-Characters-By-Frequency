 sort karna hai decreasing order me 
 approach  hai 
 1 . PQ priority QUEUE 
 2. heap se
  tree hai 
  map karege 
  e = 2
  r = 1
  t= 1
  ab ham vec me sare freq store karege 
  {(e,2),(r,1),(t,1)}
  now sort karege vec
  sort(vector.begin(),vector.end(0, comp

  another tarika hai Bina map ke 
  ASCI table hai usssme A-Z,a-z hao 
  dec char         dec    char 
  65   A            122     z     , t = 116, r =114 , e = 101
  0 1.....101...114....116........122
  __________________________________
  |        2     1      1            |
  |__________________________________|
  vector ko populate  kar diye 
  (e,2) (r,1) (t,1)
  jyada freq pehle ayega , sort kareege decending order me 
  vec of pair = <char , int > // int = freq 
  sort (begin (vec), end (vec), lambda );
  auto lambda = (pair <char , int >&P1),
  (pair <char , int >&P2)
  return p1.second >p2.second 
  };
  
          
       
  
  
  
  
