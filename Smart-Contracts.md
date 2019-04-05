

Name: Master Property Value

Symbol: MPV

Decimals: 18


## Basic Concept

We would like to develop an asset-backed token with the concept similar to TUSD. It is a fungible token without having a fixed amount of token supply. Token will only be minted after the asset portfolio we have collateralized to independant chartered trust companies. Token holder are able to redeem these assets with token.

We need to store a list of assets information in the smart contract. Whenever asset is being added, new token can be created. Each asset will have a corresponding amount of token created, and this number of tokens is permanent. Token holder can redeem the property if they have sufficient amount of token to do so. Hence, for any given point of time, the total assets token minted will be equivalent to the total supply of our token.

Later on, investors can use their token to redeem for asset in the list, with the same amount of token upon the asset being added. However, this redemption is subject to the approval from the redemption admin and local authorities. If the redemption is being approved, then the token will be burned from the investor's wallet, and this asset will be set to "Redeemed" status and no longer redeemable anymore. Total token supply will be decreased and the real-world asset will be assigned ownership to the investor.




<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Untitled-document0.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](https://lh4.googleusercontent.com/S_tsB0F2P_qw_0539M3IMGbBetcRndFsGgjYY4ro-MYpQx_XjSFS-d-TKX_GafUCcEOcbvTWH_zEe__aZOFldKlRBW9DF9kPSahkdtAbKjFyzE1Il2LziXmIYbB2zBp3CaSvn3KS "image_tooltip")



## Roles



*   **Super Protector** - list of super protector of MPV. The contract start off with only 1 super protector. Requires a number of votes from super protector to perform actions immediately as below:
    1. Add super protector
    2. Remove super protector
    3. Add basic protector
    4. Remove basic protector
    5. Pause contract
    6. Unpause contract
    7. Set votes required from super protector for any action
    8. Set votes required from basic protector for any action
    9. Set votes required from minting admin to initiate minting countdown
    10. Set votes required from redemption admin to initiate burning countdown
    11. Set countdown hours for burning  - default 48 hours
    12. Set countdown hours minting  - default 48 hours
    13. Set countdown hours for user changing transfer limit - default 48 hours
    14. Set countdown hours for user delayed transfer - default 48 hours

    Change of address of any roles or the number of votes required for actions will reset / remove all incomplete voting process. Super protectors should not able to vote on actions that are more than 1 week ago.

*   **Basic Protector** - list of protector of MPV. Basic protector is managed by super protectors. Requires a number of votes from basic protectors to perform actions immediately  as below:
    15. Add operation admin
    16. Remove operation admin
    17. Add minting admin
    18. Remove minting admin
    19. Add redemption admin
    20. Remove redemption admin
    21. Remove from whitelist
        *   Should be able to remove multiple addresses at the same time
    22. Set minting receiver wallet address (moved)
    23. Set redemption fee - default to a fixed 0.1mpv token (moved)
    24. Set redemption fee receiving wallet address (moved)
    25. Set enlisted asset to reserved status
        *   Should be able to set multiple assetID at the same time
    26. Set reserved asset back to enlisted status
        *   Should be able to set multiple assetID at the same time
    27. Cancel minting (only 1 vote required)
    28. Cancel redemption (only 1 vote required)

    Basic protectors should not able to vote on actions that are more than 1 week ago.

*   **Operation admins** - admins who manage the whitelist and asset reservation. Responsible to:
    29. Add to whitelist 
        *   require unique address
        *   Should be able to add multiple addresses at the same time
*   **Minting admins** - admins who is responsible to add new token circulation that able to:
    30. Add file for notarization
        *   Produces an ID and hash kept in blockchain
    31. Remove notarization hash
        *   Only if the notarization ID not being used in any non-destroyed asset
    32. Add pending asset
        *   Removes all active votes
    33. Destroy pending asset
        *   Removes all active votes
    34. Cast vote to initiate minting countdown
        *   Only able to cast when there are at least 1 pending asset
*   **Redemption admins** - admin who is responsible to burn away token, able to:
    35. Reject redemption request
    36. Cast vote to approve to initiate burning countdown
*   **Token Holders** - anyone who owns MPV token, able to:
    37. Transfer token
    38. Create redemption request (burning of token)
    39. Cancel redemption
        *   only before any votes are cast from redemption admins


## Minting process:

This section covers from the beginning of the minting process until the asset is being enlisted successfully.

For each asset to be enlisted, appraiser will first value the asset. Then we will come out with a file mapping a unique assetID for each real estate asset, the corresponding valuation for each asset, and the amount of token that would be minted from this specific asset (derived off-chain from our formula). This file will be notarized with the blockchain that maps a hash to a notarization ID.

Minting admin will utilize a web tool to input in a list of assets with the following attributes:



1. asset ID - a unique combination of alphanumeric characters
2. number of tokens minted
3. A notarization ID

Number of tokens minted for each asset must always be greater than 0. We must keep the record of the time and admin that added a specific asset into the list and also all the events of changes of asset status.  

These newly added list of assets will have a default status as **"Pending"**. Tokens will not be minted at this time. All minting admins are able to cast votes to confirm enlisting all the pending list of assets. Minting admins will not able to cast any votes during the absence of pending assets.

A certain number of votes are required from minting admins in order to start the countdown of 48 hours. This should be a variable that records the number of hours of countdown required for the minting process to be executed. Super protector can change the number of hours required. 

If minting admins attempt to change the pending list during the voting process, including [to add new pending** **asset to the list] or [to remove any pending asset from the list]:



1. Before sufficient votes for countdown:
*   all previous votes will be cleared, admins are required to vote again
2. After sufficient votes for countdown:
*   The request to make any change to the pending asset will fail. Admin will have to try again after the countdown had finished or cancelled by protector

During the 48 hours countdown, basic protectors can cancel this minting process and all the previous votes and the countdown will be cleared. All the pending assets will remain their status as pending at the end of the countdown.

At the end of the countdown, if the protector does not interrupt the process,  the token minting process will be executed. This will 



1. The amount of new token minted is the sum of number of tokens minted from ALL pending asset. New tokens minted will be added to a wallet designated by the super protector (the minting receiver wallet).
2. Increase the total token supply.
3. Update the status of the pending assets to **"Enlisted"**. 


## Burning process:

Token holder are able to initiate redemption for an asset if:



1. The asset with the status **"enlisted"**
2. The redemption request must comes from 1 single wallet address with remaining token balance [**equals to** or **greater than**] the sum of** [token minted of that specific asset** plus the **redemption fee**]. 

When a token holder initialized a redemption request, If all the conditions are met, then status of this asset will be flagged as **locked** to prevent other ppl to create redemption request to the same asset. Note that token holder can place redemption request for multiple assets at the same time, as long as all the conditions could be satisfied.

First the individual token holder will need to choose an asset for redemption. Let say an asset had contributed to total of 1000 tokens minted and the redemption fee is **0.1mpv**, he must possess at least **1000.1 mpv tokens **in his wallet before he can create this redemption request. Then, the redemption fee of 0.1mpv will be transferred into the **redemption fee receiver wallet **designated by the basic protector. Meanwhile, the 1000 mpv tokens will remain 'frozen' in his wallet, he must always have a minimum balance of 1000 tokens in his wallet as long as this redemption request remains pending. These frozen tokens can only be unlocked when



1. The same redeemer cancelled the locking (only able to do so before any redemption admin started to approved the redemption)
2. Redemption admin rejects the redemption

A redemption request can only be approved or rejected. Requires a minimum % of votes from redemption admins in order to approve the request, and only 1 vote is required to reject the request. 



1. If the redemption is approved
    1. The countdown will start upon sufficient votes from redemption admins. Execution will be commenced after 48 hours.
    2. When the countdown finishes:
        1. Tokens will be burned from the redeemer's wallet
        2. Decrease the total supply 
        3. Asset will be flagged as 'redeemed'
2. If the redemption is rejected
    3. Remove the asset from 'locking' status
    4. Release the 'frozen' amount in that wallet

Note that the redemption fee is **non-refundable** even it is being rejected or cancelled by the token holder.

Super protector can cancel the burning countdown process within the 48 hours countdown. The approval votes for this redemption will be removed but the asset will remain as locked status and the token required for this redemption will remain frozen in the token holder's wallet.


## Restrictions



1. Whitelisting - the recipients of the token must register at our official portal and have his wallet address whitelisted before he can receive any of our token. Those wallet address that are not in the whitelist will not able to receive our token.
2. Transferring token
    1. Amount of transfer must be equals to or lesser than the [wallet balance minus 'freezed' amount due to midst of redemption]
    2. Recipient must be in whitelist


## Other functionalities:



1. Super protector can pause the whole smart contract to 
    1. Stop all token transfer activities
    2. Halt all countdowns
    3. Prevent redemption
2. A utility function to sum up total tokenMinted from the list of assets for each asset status


## Additional features for added security



1. Multisignature feature
    1. Users are able to setup multisig for their wallet by adding other co-signer addresses.
    2. All the co-signers are required to confirm for any actions taken by the base wallet such as:
        1. Transfer token
        2. Redeem asset
        3. Set daily transfer limit
2. Transfer limit
    3. Users are able to set transfer limit of their wallet address with 48 hours delay before it is going to take effect [adjustable by protector]
    4. If they have set a limit to their wallet address, they will not able to transfer amount more than the limit in the same day. 
    5. If they wish to change the limit it should take 48 hours to take effect and they could cancel it during the countdown.
    6. If they wish to transfer more than the limit, they can use the delayed transfer function which ignores the transfer limit but will go into 48 hours of countdown.
