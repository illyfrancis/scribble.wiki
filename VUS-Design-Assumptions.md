## UAF

### Dual Account Service

    enum DualAccountType {
      A_TYPE,
      B_TYPE,
      C_TYPE
    }

    interface DualAccountService {
      DualAccountType determineType(Integer accountNumber);
    }

Q: What if the type cannot be determined for the given account number?