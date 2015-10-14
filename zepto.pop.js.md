# demo code
## base way
`$("#foo").pop({msg:'hello , I am alerted!'})`

## options
`$("#foo").pop({
  width:'80%',
  msg:'bar',
  cfmOnly:false,
  cfmCall:callBack,
  effect:'bounceInDown',
  cfmText:'OK',
  tapDispear:false
})`
### width
*we use % unit to set the width of the pop panel to achieve the flex layout.
### msg
* the message you need to alert

### cfmOnly
* the default value is true,you will have only one button in the alert panel, if you set the value to false, you will get two buttons

### cfmCall
* the callBack function after you've clicked the confirm button.
* cancelCall is same as the cfmCall.

### cfmText
* you can define the innerText of the confirm button, so is the cancel button( by using the key 'cancelText').

### tapDispear
* usually we will have a overlayer to mask the total page, if you tap the mask, the pop will disapear,but if you set the 'tapDispear' false, the pop will not disapear after you tap the mask. 