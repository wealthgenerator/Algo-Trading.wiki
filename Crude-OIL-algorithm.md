 # Second Algorithm
Sell the the contract when premium (price difference between current month and next month contract) is above 140 and SMA10 is lower than SMA20 of 15 minute candle close. And buy the contract when MA20[i]<SMA10[i] and premium[i]<90.


```
def  algo2():
   
    open_premium = 0.0; close_premium = 0.0
    total_profit = 0.0; total_number_trade = 0; above = 1
    l = 0
    for i in range(51,N):
        #print(SMA20[i])
        
        if SMA20[i]>SMA10[i] and premium[i]>140 :
            if l==0: 
                open_premium = current_close.values[i] 
                print("sold contract on %s with current_close[i]=%s and  premium[i]=%s"%( date[i], current_close[i], premium[i]))
                total_number_trade =  total_number_trade + 1
            l=1
        if SMA20[i]<SMA10[i] and premium[i]<90:
            if l==1:
                close_premium = current_close.values[i] 
                #print("exit premium on %s"%date[i], current_close[i], N_close[i],close_premium, premium[i])
                
                profit = open_premium - close_premium
                total_profit = total_profit + profit
                print("closing on date: %s with current_close[i]=%s, profit=%s, total profit=%s,  total_number_trade=%s for the month %s:"%(date[i], current_close[i],profit, total_profit,  total_number_trade, Month))
            l=0

```
***
**Profit for 15 mins candle:**
***
1. sold contract on 2023-09-28 12:45:00+05:30 with current_close[i]=7837 and  premium[i]=177
1. closing on date: 2023-10-03 12:45:00+05:30 with current_close[i]=7350, **profit=487**, **total profit=487.0**,  total_number_trade=1 for the month OCT
1. sold contract on 2023-10-03 18:00:00+05:30 with current_close[i]=7392 and  premium[i]=143
1. closing on date: 2023-10-05 12:30:00+05:30 with current_close[i]=7050, **profit=342**, **total profit=829.0**,  total_number_trade=2 for the month OCT
1. sold contract on 2023-10-06 20:15:00+05:30 with current_close[i]=6877 and  premium[i]=141
1. closing on date: 2023-10-06 22:15:00+05:30 with current_close[i]=6887, **profit=-10**, **total profit=819.0**,  total_number_trade=3 for the month OCT
***
**Profit for 5 mins candle:**
***
* sold contract on 2023-09-04 10:30:00+05:30 with current_close[i]=7010.0 and  premium[i]=181.0
* closing on date: 2023-09-04 16:35:00+05:30 with current_close[i]=7000.0, profit=10.0, total profit=10.0,  total_number_trade=1 for the month OCT
* sold contract on 2023-09-19 21:40:00+05:30 with current_close[i]=7598.0 and  premium[i]=158.0
* closing on date: 2023-09-20 10:45:00+05:30 with current_close[i]=7461.0, profit=137.0, total profit=147.0,  total_number_trade=2 for the month OCT
* sold contract on 2023-09-20 23:25:00+05:30 with current_close[i]=7465.0 and  premium[i]=143.0
* closing on date: 2023-09-21 10:35:00+05:30 with current_close[i]=7396.0, profit=69.0, total profit=216.0,  total_number_trade=3 for the month OCT
* sold contract on 2023-09-21 20:50:00+05:30 with current_close[i]=7521.0 and  premium[i]=147.0
* closing on date: 2023-09-21 21:15:00+05:30 with current_close[i]=7479.0, profit=42.0, total profit=258.0,  total_number_trade=4 for the month OCT
* sold contract on 2023-09-28 09:00:00+05:30 with current_close[i]=7855.0 and  premium[i]=179.0
* closing on date: 2023-10-03 12:40:00+05:30 with current_close[i]=7355.0, profit=500.0, total profit=758.0,  total_number_trade=5 for the month OCT
* sold contract on 2023-10-03 22:35:00+05:30 with current_close[i]=7454.0 and  premium[i]=158.0
* closing on date: 2023-10-05 18:25:00+05:30 with current_close[i]=6959.0, profit=495.0, total profit=1253.0,  total_number_trade=6 for the month OCT
* sold contract on 2023-10-05 19:35:00+05:30 with current_close[i]=6983.0 and  premium[i]=146.0
* closing on date: 2023-10-06 10:35:00+05:30 with current_close[i]=6886.0, profit=97.0, total profit=1350.0,  total_number_trade=7 for the month OCT
* sold contract on 2023-10-06 18:20:00+05:30 with current_close[i]=6897.0 and  premium[i]=152.0
* closing on date: 2023-10-06 19:15:00+05:30 with current_close[i]=6828.0, profit=69.0, total profit=1419.0,  total_number_trade=8 for the month OCT
* sold contract on 2023-10-09 11:05:00+05:30 with current_close[i]=7173.0 and  premium[i]=161.0
* closing on date: 2023-10-09 18:35:00+05:30 with current_close[i]=7154.0, profit=19.0, total profit=1438.0,  total_number_trade=9 for the month OCT
* sold contract on 2023-10-09 22:10:00+05:30 with current_close[i]=7175.0 and  premium[i]=142.0
* closing on date: 2023-10-11 21:35:00+05:30 with current_close[i]=7007.0, profit=168.0, total profit=1606.0,  total_number_trade=10 for the month OCT
* sold contract on 2023-10-12 21:10:00+05:30 with current_close[i]=6986.0 and  premium[i]=142.0
* closing on date: 2023-10-13 09:20:00+05:30 with current_close[i]=6966.0, profit=20.0, total profit=1626.0,  total_number_trade=11 for the month OCT
* sold contract on 2023-10-16 12:30:00+05:30 with current_close[i]=7296.0 and  premium[i]=141.0
* closing on date: 2023-10-16 13:05:00+05:30 with current_close[i]=7272.0, profit=24.0, **total profit=1650.0**,  total_number_trade=12 for the month OCT

 # Third Algorithm
  BUY the the contract when premium is below 50 and SMA10> SMA20 of 15 minute candle close. And Sell the contract when MA20[i]>SMA10[i] and premium[i]<90.

```
def  algo3():
    open_premium = 0.0; close_premium = 0.0
    total_profit = 0.0; total_number_trade = 0; above = 1
    l = 0
    for i in range(51,N):
        #print(SMA20[i])
        
        if SMA20[i]<SMA10[i] and premium[i]<50 :
            if l==0: 
                open_premium = current_close.values[i] 
                print("Bought contract on %s with current_close[i]=%s and  premium[i]=%s"%( date[i], current_close[i], premium[i]))
                total_number_trade =  total_number_trade + 1
            l=1
        if SMA20[i]>SMA10[i] and premium[i]>90:
            if l==1:
                close_premium = current_close.values[i] 
                #print("exit premium on %s"%date[i], current_close[i], N_close[i],close_premium, premium[i])
                
                profit = -open_premium + close_premium
                total_profit = total_profit + profit
                print("closing on date: %s with current_close[i]=%s, profit=%s, total profit=%s,  total_number_trade=%s for the month %s"%(date[i], current_close[i],profit, total_profit,  total_number_trade, Month))
            l=0
```
***
Profit for 15 mins candle:
***
1.  Bought contract on 2023-09-06 12:15:00+05:30 with current_close[i]=7138 and  premium[i]=26
1. closing on date: 2023-09-15 19:00:00+05:30 with current_close[i]=7418, **profit=280**, **total profit=280.0**,  total_number_trade=1 for the month OCT
2. Bought contract on 2023-09-15 21:15:00+05:30 with current_close[i]=7455 and  premium[i]=41
2. closing on date: 2023-09-22 21:30:00+05:30 with current_close[i]=7452, **profit=-3**, **total profit=277.0**,  total_number_trade=2 for the month OCT.

***
Profit for 5 mins candle:
***
* Bought contract on 2023-09-05 15:35:00+05:30 with current_close[i]=7003.0 and  premium[i]=35.0
* closing on date: 2023-09-07 21:10:00+05:30 with current_close[i]=7210.0, profit=207.0, total profit=207.0,  total_number_trade=1 for the month OCT
* Bought contract on 2023-09-07 22:05:00+05:30 with current_close[i]=7162.0 and  premium[i]=43.0
* closing on date: 2023-09-07 22:50:00+05:30 with current_close[i]=7164.0, profit=2.0, total profit=209.0,  total_number_trade=2 for the month OCT
* Bought contract on 2023-09-08 09:00:00+05:30 with current_close[i]=7116.0 and  premium[i]=46.0
* closing on date: 2023-09-19 19:30:00+05:30 with current_close[i]=7629.0, profit=513.0, total profit=722.0,  total_number_trade=3 for the month OCT
* Bought contract on 2023-09-20 15:15:00+05:30 with current_close[i]=7436.0 and  premium[i]=43.0
* closing on date: 2023-09-20 20:45:00+05:30 with current_close[i]=7532.0, profit=96.0, total profit=818.0,  total_number_trade=4 for the month OCT
* Bought contract on 2023-09-21 18:00:00+05:30 with current_close[i]=7437.0 and  premium[i]=26.0
* closing on date: 2023-09-21 20:30:00+05:30 with current_close[i]=7521.0, profit=84.0, total profit=902.0,  total_number_trade=5 for the month OCT
* Bought contract on 2023-09-26 18:25:00+05:30 with current_close[i]=7433.0 and  premium[i]=38.0
* closing on date: 2023-09-27 10:35:00+05:30 with current_close[i]=7592.0, profit=159.0, total profit=1061.0,  total_number_trade=6 for the month OCT
* Bought contract on 2023-10-05 18:35:00+05:30 with current_close[i]=6919.0 and  premium[i]=42.0
* closing on date: 2023-10-05 19:20:00+05:30 with current_close[i]=6951.0, profit=32.0, total profit=1093.0,  total_number_trade=7 for the month OCT
* Bought contract on 2023-10-06 21:00:00+05:30 with current_close[i]=6858.0 and  premium[i]=43.0
* closing on date: 2023-10-09 09:00:00+05:30 with current_close[i]=7153.0, profit=295.0, total profit=1388.0,  total_number_trade=8 for the month OCT
* Bought contract on 2023-10-12 12:50:00+05:30 with current_close[i]=6967.0 and  premium[i]=42.0
* closing on date: 2023-10-12 15:55:00+05:30 with current_close[i]=7027.0, profit=60.0, total profit=1448.0,  total_number_trade=9 for the month OCT
* Bought contract on 2023-10-13 13:15:00+05:30 with current_close[i]=7069.0 and  premium[i]=43.0
* closing on date: 2023-10-13 17:15:00+05:30 with current_close[i]=7196.0, profit=127.0, total profit=1575.0,  total_number_trade=10 for the month OCT
* Bought contract on 2023-10-13 21:15:00+05:30 with current_close[i]=7189.0 and  premium[i]=24.0
* closing on date: 2023-10-16 11:55:00+05:30 with current_close[i]=7278.0, profit=89.0, total profit=1664.0,  total_number_trade=11 for the month OCT
* Bought contract on 2023-10-18 19:45:00+05:30 with current_close[i]=7302.0 and  premium[i]=45.0
* closing on date: 2023-10-18 20:15:00+05:30 with current_close[i]=7334.0, profit=32.0, **total profit=1696.0**,  total_number_trade=12 for the month OCT