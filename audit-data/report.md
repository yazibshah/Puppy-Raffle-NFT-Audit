---
title: PasswordStore Audit Report
author: Muhammad Yazib
date: June 11, 2023
header-includes:
  - \usepackage{titling}
  - \usepackage{graphicx}
---

\begin{titlepage}
    \centering
    \begin{figure}[h]
        \centering
        \includegraphics[width=0.5\textwidth]{logo.pdf} 
    \end{figure}
    \vspace*{2cm}
    {\Huge\bfseries Protocol Audit Report\par}
    \vspace{1cm}
    {\Large Version 1.0\par}
    \vspace{2cm}
    {\Large\itshape Cyfrin.io\par}
    \vfill
    {\large \today\par}
\end{titlepage}

\maketitle

<!-- Your report starts here! -->

Prepared by: Muhammad Yazib Blockchain Developer & Security researcher:

# Conside
# Table of Contents
- PasswordStore Audit Report
- [Protocol Summary](#protocol-summary)
- [Disclaimer](#disclaimer)
- [Risk Classification](#risk-classification)
- [Audit Details](#audit-details)
  - [Scope](#scope)
  - [Roles](#roles)
- [Executive Summary](#executive-summary)
  - [Issues found](#issues-found)
- [Findings](#findings)
- [High](#high)
- [Medium](#medium)
- [Low](#low)
- [Informational](#informational)
- [Gas](#gas)

# Protocol Summary
The PasswordStore contract allows an owner to store and retrieve a private password. It uses access control to restrict password access to the contract owner. However, the setPassword function lacks access control, allowing anyone to change the password. This vulnerability undermines the contract’s intended security.



# Disclaimer

This smart contract is provided for educational and demonstration purposes only. It may contain security vulnerabilities and should not be used in production environments without proper auditing and testing. The author and publishers are not responsible for any loss or damage caused by the use or misuse of this code. Always consult a professional before deploying smart contracts on the blockchain.

# Risk Classification

|            |        | Impact |        |     |
| ---------- | ------ | ------ | ------ | --- |
|            |        | High   | Medium | Low |
|            | High   | H      | H/M    | M   |
| Likelihood | Medium | H/M    | M      | M/L |
|            | Low    | M      | M/L    | L   |

We use the [CodeHawks](https://docs.codehawks.com/hawks-auditors/how-to-evaluate-a-finding-severity) severity matrix to determine severity. See the documentation for more details.

# Audit Details 

Commit HAsh
```
7d55682ddc4301a7b13ae9413095feffd9924566
```
## Scope 

```
./src/
#-- PasswordStore.sol
```
## Roles
- Owner: The User who save the password and read the pawssword.
- Outsides: no one else should be able to set the and read the password.
# Executive Summary
## Issues found
| Severity | Number of issues found |
| -------- | ---------------------- |
| High     | 2                      |
| Medium   | 0                      |
| low      | 0                      |
| Info     | 1                      |
| Total    | 3                      |

# Findings
## High
### [H-1] Storing the password on-chain makes it visible to anyone, and no longer private.

##  Description: 
 All data stored on-chain is visiable to anyone, and can be read directly from the blockchain.
 The `PasswordStore::s_password` variable is intended to be private variable and only accessed through the `PasswordStore::getPassword` function, which is intended to be only called by the owner of the contract.

 we show one such method of reading any data off chain below. 
 
##  Impact:
    - Anyone can read the private password, severly breaking the functionalaity of the protocol.
##  Proof of Concept: (Proof of Code)
    - The below test cases shows how anyone can read the password directly from the blockchain.
    1. Create a locally running chain:
        ```bash
        make anvil
        ```
    2. Deploy a contract to the chain:
        ```
        make deploy
        ```
    3. Run the Storag tool:
        we use `1` because this is a storage slot of `s_pawssword` in the contract. 
        ``` cast storage <Contract Address Here> 1 --rpc-url  http://127.0.0.1:8545 ```

        you will get output that's look like this.
        `0x6d7950617373776f726400000000000000000000000000000000000000000014`

        you can then parse that hex to a string with:
        ```
        cast parse-bytes32-string 0x6d7950617373776f726400000000000000000000000000000000000000000014
        ```

        And get an output of:
        ```
        myPassowrd
        ```

##  Recommended Mitigation:
    Due to this, the overall architecture of the contract should be rethought. one could encrypt the password off-chain , and then store the encrypted password on-chain. This would require the user to remember another password off-chain to decrypt the passsword. however, you'd also likely want to remove the view function as you wouldn't want the user to accidently send a transaction with the password that decrypts your password.

##  Likelihood & Impact
- Impact: HIGH
- Likelihood:HIGH
- Severity:HIGH

## High
- Worst Offenders -> Least Bad
## Medium
## Low

### [H-2] `PasswordStore::setPassword` has no access controls, meaning a non owner could change the password 

 **Description:** The `PasswordStore::setPassword` function is set to be an `external` function, however, the natspec of the function and overall purpose of the smart contract is that `This function allows only the owner to set a new password`.
 ```javascript 
    function setPassword(string memory newPassword) external {
@>      // @audit - There is no access control
        s_password = newPassword;
        emit SetNetPassword();
    }
 ``` 

 **Impact:** Anyone can set/change the password of the contract, saverly breaking the contract intended functionality.

 **Proof of Concept:** Add the following to the `PasswordStore.t.sol` test file.
 
 <details>
 <summary>CODE</summary>

 ```javascript 
    function test_anyone_can_set_password(address randomAddress) public {
        vm.assume(randomAddress != owner);
        vm.prank(randomAddress);
        string memory expectedPassword = "myNewPassword";
        passwordStore.setPassword(expectedPassword);

        vm.prank(owner);
        string memory actualPassword= passwordStore.getPassword();
        assertEq(actualPassword, expectedPassword);
    }
 ``` 
</details>

**Recommended Mitigation:** Add an access control conditional to the `setPassword` function.
```javascript
    if(msg.sender != s_owner){
        revert PasswordStore__NotOwner();
    }
```




##  Likelihood & Impact
- Impact: HIGH
- Likelihood:HIGH
- Severity:HIGH

## High
- Worst Offenders -> Least Bad
## Medium
## Low

## Medium
## Low 
## Informational
### [S-#] The `PasswordStore::getPassword` natspac indicates a parameter that does not exist, causing the natspac to be incorrect. 

**Description:** 
```javascript
 /* @audit there is no new password parameter. */
    /* owner cannot update the password */
    function getPassword() external view returns (string memory)
```

The `PasswordStore::getPassword` function signature is `getPassword()` which is natspec say it should be `getPassword(string)`.  

**Impact:** The natspec is incorrect.

**Recommended Mitigation:** Remove the incorrect natspec lines. 

```diff
- * @param newPassword The new password to set.
```


##  Likelihood & Impact
- Impact: HIGH
- Likelihood:NONE
- Severity:Information/Gas/Non-crits

**Information** This is not a bug, but you should know about it.

## Gas 