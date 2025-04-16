### REQUEST
`0x7010 - CLIENT_AGENT_OPERATOR_COMMAND_REQUEST`

```cs
2   ushort  operatorCommand
if(operatorCommand == OperatorCommand.MakeItem)
{
    4   uint    itemId
    1   byte    amountOrPlus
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