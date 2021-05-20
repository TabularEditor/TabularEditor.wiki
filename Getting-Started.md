Case fatality rate = 
var _totalDeath = SUM(COVID[Daily deaths])
var _totalCase  = SUM('COVID'[Daily cases] )
return 
DIVIDE(_totalDeath,_totalCase)