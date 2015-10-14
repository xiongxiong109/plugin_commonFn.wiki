validator.js

It is a native plugin to validate the form values.

# Base way

***

`var validator=new Validator();`

***

`validator.add({json})`

***
`validator.add(array)`

***

`validator.valid(str,regName)`

## json and array

the json format is as follow:

{
  name:'regName',
  reg:{
    reg1:/^asdasdasdsa$/, //the RegExp
    reg2:/^1321321sdasd$/, // the RegExp,
    required: true    //a special key to judge if the field is required
  },
  msg:{
    reg1:'text1', //the reg1 text
    reg2:'text2', //the reg2 text
    required:'text3', // the required text
  }
}

the array is an array for json.

## valid(str,regName)
the formValidator is only used for str validate, we do not do dom works , we just valid the str