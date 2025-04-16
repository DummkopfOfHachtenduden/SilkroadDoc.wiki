### REQUEST
`0x7010 - CLIENT_AGENT_OPERATOR_COMMAND_REQUEST`

```cs
2   ushort  operatorCommand
if(operatorCommand == OperatorCommand.MakeItem)
{
    4   uint    itemId
    1   byte    amountOrPlus
}
else if(operatorCommand == OperatorCommand.LoadMonster)
{
    4   uint    monsterId
    1   byte    amount
    1   byte    type // 0 = General, 17 = Champion, ...
}
```

### RESPONSE
`0xB010 - SERVER_AGENT_OPERATOR_COMMAND_RESPONSE`

```cs
1   byte    result
if(result == 1)
{
    2   ushort  operatorCommand
}
else if(result == 2)
{
    2   ushort  errorCode
}
```

See also:
* [[OperatorCommand]]