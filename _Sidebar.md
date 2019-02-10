```
for(let i=0; i<list.length-1; i++) {
  console.log('outer lop')
  for(let y=0; y<list.length-1-i; y++) {
    console.log('-----inner lop')
    if(list[y] === list[y+1]) {
      list.splice(y, 1);
    }
  if(list[y]>list[y+1]) {
      let aa= y+1;
      sort(list,y,aa);    
    }
  }
 
  
}
console.log(list)
function sort(list, i, aa){
      var temp = list[i];
      list[i]=list[aa];
      list[aa] = temp;
    }
```