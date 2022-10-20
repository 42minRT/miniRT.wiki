 malloc으로 어떤것을 할당하는 함수는 함수명 앞에 new_를 붙인다.


` ex) new_sphere();`

---

 malloc앞에 자료형을 붙이지 않는다. 


 `ex) scene = malloc(sizeof(t_scene));`

---

 return 값은 가능한 단순하게 유지한다. 

ex) ❌`return (vmin(vmult_(light_color, scene->rec.albedo), color3(1, 1, 1)));`


---

 함수이름은 동사로 시작한다. 

ex) `is_space()`


ex) ⭕️ `return (min_light)`

---

if else 보다는 early return을 선호한다.

ex) ❌
```C
if (___)
{
    return (~~~);
}
else 
{
    return (~~);
}
```


ex) ⭕️ 
```C
if (__)
    return (~~~);
return (~~);
```

---

함수이름은 동사로 시작한다.

ex) `is_space()`