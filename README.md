# ai-notebook
INSERT INTO public."tTreasuryBalanceCheckpoint" (
    "entityId", "entityAccountId", currency, "datetimeStr", timezone, datetime, 
    balance, creator, "createdAt", "updatedAt", "userId", 
    "sourceId", "providerId", price, "balanceFC"
)
SELECT 
    "entityId", 1585, currency, "datetimeStr", timezone, datetime, 
    balance, creator, '2025-04-16 15:15:15.000 +0800', '2025-04-16 15:15:15.000 +080', "userId", 
    3598, "providerId", price, "balanceFC"
FROM public."tTreasuryBalanceCheckpoint"
where "sourceId" = 741
and "creator"='SOURCE'
and "entityAccountId"=672
and "entityId" = 10
and "deletedAt" is not null;



INSERT INTO public."tTreasuryBalanceCheckpoint" (
    "entityId", "entityAccountId", currency, "datetimeStr", timezone, datetime, 
    balance, creator, "createdAt", "updatedAt", "userId", 
    "sourceId", "providerId", price, "balanceFC"
)
SELECT 
    "entityId", 1586, currency, "datetimeStr", timezone, datetime, 
    balance, creator, '2025-04-16 15:15:15.000 +0800', '2025-04-16 15:15:15.000 +080', "userId", 
    3599, "providerId", price, "balanceFC"
FROM public."tTreasuryBalanceCheckpoint"
where "sourceId" = 694
and "creator"='SOURCE'
and "entityAccountId"=760
and "entityId" = 10
and "deletedAt" is not null;
