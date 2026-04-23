# The Money Library: A Decentralized Trust-Based Credit System Built on Gnosis Circles V2

> - The Money Library is a decentralized credit organization leveraging Gnosis Circles V2, where trust relationships determine borrowing capacity.
> - Depositors provide funds and receive deposit tokens representing their stake, which can be used as collateral for loans.
> - Borrowers can borrow up to the lesser of a system-wide default limit or the total unused deposits of their 1st-degree trusted connections.
> - Loans are secured by minting loan tokens to depositors and burning deposit tokens as collateral, with repayments split between principal and interest.

---

## Introduction

The traditional financial system relies heavily on centralized institutions such as banks to facilitate lending and borrowing, often requiring extensive credit checks and collateral. This centralized approach, while widely adopted, suffers from inefficiencies, lack of transparency, and limited accessibility, especially for individuals with limited or no credit history. The advent of decentralized finance (DeFi) has introduced innovative models that leverage blockchain technology and smart contracts to create more open, transparent, and trust-based financial systems.

The Money Library is a proposed decentralized credit organization built on Gnosis Circles V2, a blockchain-based system that transforms human trust relationships into economic infrastructure. By utilizing a network of trust connections, the Money Library aims to provide a more equitable, accessible, and transparent lending system. This paper explores the core principles, mechanisms, and operations of the Money Library system, including the roles of depositors, borrowers, and the bank. It also critically evaluates potential vulnerabilities and risks that could compromise the system’s integrity and stability.

---

## System Design and Mechanics

### Overview of Gnosis Circles V2

Gnosis Circles V2 is a decentralized system that enables individuals to issue their own personal currencies (CRC tokens) and establish trust relationships that determine the acceptance and exchange of these currencies. Unlike traditional financial systems, Gnosis Circles V2 does not rely on centralized banks or oracles to determine value; instead, value is derived from the network of trust connections between users. This trust-based system allows for the creation of a decentralized economic infrastructure where users can exchange value based on mutual trust.

A key innovation in Gnosis Circles V2 is the introduction of Group Currencies, which allow communities to coordinate economically by minting a shared currency backed by the personal CRC tokens of group members. This mechanism facilitates larger-scale economic coordination and enhances liquidity within trusted circles. Additionally, the system incorporates a demurrage mechanism, where CRC tokens gradually lose value at a 7% annual rate, encouraging spending and engagement while maintaining a stable supply equilibrium.

### Roles and Interactions in the Money Library

The Money Library system operates with three primary roles: depositors, borrowers, and the bank. Depositors provide funds into the lending pool and receive deposit tokens representing their stake. These deposit tokens serve as collateral for loans issued by the bank. Borrowers, who are trusted by depositors, can borrow funds up to a limit determined by the total deposits of their 1st-degree trusted connections or a system-wide default limit, whichever is smaller. This trust-based borrowing limit ensures that loans are backed by real economic relationships rather than arbitrary credit scores.

When a loan is issued, the bank mints loan tokens to depositors proportional to their contributions and burns the corresponding deposit tokens, locking the funds as collateral. The borrower receives the loan amount in the chosen currency (e.g., BREAD, USDC, EURe). Repayments are split into principal and interest, with 90% of the interest distributed to depositors and 10% retained by the bank. This incentivizes depositors to provide liquidity and ensures the bank’s sustainability.

### Borrower Qualification
To be a borrower, a person must have a Circles account with a minimum trust score.    

In addition, if a user does not have any mutual trust connections with other users, they will not have any borrowing capacity.

If a Borrower's account has any unpaid loans (determined by any loan tokens existing in a Depositor account), 
they will not have any borrowing capacity until the loan is fully repaid.  

### Lender Qualification
To be a lender, a person must have a Circles account with a minimum trust score.

If a lender is also a borrower, and has an outstanding loan that has not been paid for 3 months, their
deposits may be transferred to pay the loan.

### Interest Rate Model and Dynamic Adjustments

The Money Library proposes an interest rate model starting with AAVE’s deposit rate for the borrowed currency plus 1%. AAVE’s dynamic interest rate model adjusts lending and borrowing rates based on supply and demand conditions, aiming to maintain an optimal utilization rate of the liquidity pool. This model is highly sensitive to parameter choices and market conditions, which underscores the importance of careful tuning to avoid catastrophic outcomes.

The Money Library could adopt a similar dynamic adjustment mechanism to respond to market conditions, ensuring sustainability and fairness. For instance, if the utilization rate of the lending pool exceeds a certain threshold, interest rates could rise quickly to attract more liquidity or discourage further borrowing. Conversely, lower utilization rates could trigger decreased interest rates to attract borrowers.

### Excess Reserves and Social Impact Loans

Excess reserves within the Money Library—derived from the bank's share of interest, unclaimed funds from inactive wallets, or other surpluses—will be made available to provide low-interest loans. Priority for these loans will be given to projects under the Breadchain Cooperative and other socially advantageous initiatives that align with the system's values of equity and community empowerment. This mechanism ensures that the system's growth directly contributes to the broader social economy.

---

## Example Scenario: Bob, Charlotte, and Joy

To illustrate the Money Library’s functionality, consider the following scenario involving three participants: Bob, Charlotte (depositors), and Joy (borrower).

- **Initial Deposits**:  
  Bob deposits 1500 BREAD and receives 1500 deposit tokens.  
  Charlotte deposits 500 BREAD and receives 500 deposit tokens.

- **Loan Issuance**:  
  Joy, who is trusted by both Bob and Charlotte, requests a loan of 400 BREAD for 1 year at a 5% annual interest rate.  
  The bank checks Joy’s trusted circle (Bob and Charlotte) and confirms that their total deposits (2000 BREAD) exceed the system-wide default limit (e.g., 500 BREAD).  
  The bank approves the loan and mints loan tokens:
    - 300 loan tokens to Bob (75% of the loan).
    - 100 loan tokens to Charlotte (25% of the loan).  
      The bank burns 300 deposit tokens from Bob’s wallet and 100 deposit tokens from Charlotte’s wallet, locking their funds as collateral.  
      Joy receives 400 BREAD.

- **Monthly Repayment**:  
  Joy repays 34.24 BREAD (33.21 principal + 1.03 interest).  
  The bank splits the payment:
    - 10% of interest (0.103 BREAD) goes to the bank.
    - 90% of interest (0.927 BREAD) is split proportionally to Bob (0.695 BREAD) and Charlotte (0.232 BREAD).  
      The principal repayment (33.21 BREAD) is split proportionally:
    - Bob receives 24.91 BREAD.
    - Charlotte receives 8.30 BREAD.  
      The bank burns loan tokens proportional to the principal repaid and mints new deposit tokens representing the returned principal + interest.

- **Default Handling**:  
  If Joy defaults, the tokens for her loan remain in the wallets of the depositors who were not paid.

- **Dead Wallet Handling**:  
  If Bob’s wallet becomes inactive for 12 months, his 300 loan tokens are marked invalid.  
  The 300 BREAD collateral is held in reserve for 6 months.  
  If unreclaimed, the funds are declared common property and moved to reserves.

- **Loan Token Transfer**:
  Bob decides to sell 100 of his loan tokens to Gary, a third party.
    1. Bob sends 100 loan tokens from his wallet to Gary's wallet.
    2. Gary registers with the Money Library with his wallet address and gives permission to exchange loan tokens. His wallet is scanned and registered as being involved in the loan.
    3. Joy makes a monthly payment of 34.24 BREAD.
    4. Joy's payment is now distributed to Bob (200 tokens), Charlotte (100 tokens), **and** Gary (100 tokens), in proportion to the amount of loan tokens in each of their wallets.

---

## Potential Vulnerabilities and Risks

### Fake Trust Relationships

The Money Library relies heavily on trust relationships to determine borrowing capacity.  Since we are depending on 
the Circles network, we do not have to worry about fake trust relationships - however, if users are overaly promiscious
with their trust relationships, they could find themselves making a large number of risky loans.

### Loan Defaults and Cascading Effects

Loan defaults pose a significant risk to the Money Library system. A single default could trigger a cascading effect, 
leading to financial instability and potential insolvency of the lending institution. The absence of off-chain 
enforcement mechanisms in decentralized systems exacerbates this risk, as there is no centralized authority to intervene
and mitigate the impact of defaults.

### Interest Rate Manipulations

The proposed interest rate model, while dynamic and responsive to market conditions, is vulnerable to manipulation 
through oracle attacks or price feed exploits. Bad actors could manipulate interest rates by compromising the data 
feeds used to determine rates, leading to unfair lending practices and financial instability. Flash loan exploits and 
reentrancy attacks are additional vectors that could be used to manipulate interest rates and exploit vulnerabilities 
in smart contracts.

### Smart Contract Risks and Governance

The automation of transactions through smart contracts introduces risks such as bugs in token minting/burning logic and 
reentrancy attacks during repayment processing. These vulnerabilities could be exploited to drain funds or disrupt the 
system’s operations. The decentralized nature of the system also raises governance and regulatory challenges, as the 
lack of centralized oversight increases the risk of fraudulent activities and the potential inadequacy of capital 
reserves.

---

## Summary Table: Comparison of Money Library with Traditional Lending and Other DeFi Protocols

| Feature                        | Money Library (Gnosis Circles V2)           | Traditional Lending                  | Other DeFi Protocols (e.g., AAVE, Compound)       |
|-------------------------------|---------------------------------------------|------------------------------------|--------------------------------------------------|
| **Trust Mechanism**            | Trust relationships determine borrowing capacity | Centralized credit scores and collateral | Collateral-based, algorithmic trust models       |
| **Interest Rate Model**        | Dynamic, based on AAVE’s model + 1%, adjustable | Fixed or variable, set by institution | Dynamic, algorithmically adjusted based on supply/demand |
| **Collateral Handling**        | Deposit tokens burned as collateral, loan tokens minted | Physical or financial assets as collateral | Crypto assets as collateral, liquidation mechanisms |
| **Default Handling**           | Collateral deducted from depositors, loan tokens burned | Legal enforcement, asset seizure | Automated liquidation, penalty mechanisms          |
| **Governance and Regulation** | Decentralized, community-driven governance | Centralized, regulated by financial authorities | Decentralized, DAO-driven governance               |
| **Vulnerabilities**           | Fake trust relationships, oracle manipulations, smart contract bugs | Fraud, regulatory non-compliance | Oracle failures, smart contract exploits, liquidity risks |

---

## Conclusion

The Money Library system presents an innovative decentralized credit model built on Gnosis Circles V2, leveraging trust relationships to determine borrowing capacity and utilizing deposit and loan tokens to manage collateral and repayments. This system offers a transparent, equitable, and accessible alternative to traditional lending institutions by eliminating centralized control and introducing dynamic interest rate mechanisms.

However, the system is not without risks. Potential vulnerabilities such as fake trust relationships, loan defaults, interest rate manipulations, and smart contract exploits pose significant threats to the system’s stability and user trust. Addressing these vulnerabilities requires robust security measures, including enhanced fraud detection systems, regulatory oversight, and comprehensive smart contract auditing.

By carefully designing and implementing these safeguards, the Money Library system can enhance its security and reliability, making it a trustworthy and sustainable decentralized financial ecosystem. This system has the potential to redefine decentralized finance by empowering individuals through trust-based lending, fostering a more inclusive and equitable financial future.