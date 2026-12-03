# MD SHAFIQUL ISLAM SHRABAN — Multi-Cloud Security Architecture Central Catalog

> **5-Pillar Global Search Index** (Use browser `Find in page` with any keyword like `IAM`, `OIDC`, `SCIM`, `Q Business`, `STS`, `TIP`, `KMS`, or `Cleanup`).

## Pillar-01: Identity, Access Management & Multi-Account Governance
### Subject-01: IAM Identity Center — Empowering Secure Access to Generative AI Applications

| Code File | Keywords & Architecture Controls |
| :--- | :--- |
| `code_01_idc_account_instance_bootstrap.py` | IAM Identity Center, Account Instance, Portal URL, Account Lock |
| `code_02_idc_api_otp_auth_hardening.py` | API Email OTP, Production MFA Posture, FIDO2, TOTP |
| `code_03_identity_store_user_group_provision.py` | Identity Store, Qusers Group, User Provisioning, Membership |
| `code_04_scim_inbound_provisioning_guard.py` | SCIM v2 Endpoint, Bearer Token Rotation, ExternalIds, Okta, Entra |
| `code_05_saml_idp_metadata_trust_verifier.py` | SAML 2.0 IdP, ACS URL, Issuer URL, Active Directory Guard |
| `code_06_q_developer_profile_bootstrap.py` | Amazon Q Developer Profile, CodeWhisperer, IDE Workforce SSO |
| `code_07_q_developer_subscription_enforcer.py` | Amazon Q Developer Pro Subscription, Qusers, AccessDenied Guard |
| `code_08_q_developer_ide_session_policy.py` | Q Developer IDE OIDC Device Flow, 90-Day Session Policy |
| `code_09_q_business_app_provisioner.py` | Amazon Q Business, AWS_IAM_IDC, Document ACLs |
| `code_10_q_business_web_experience_guard.py` | Q Business Web Experience Portal, Group Subscription |
| `code_11_oidc_jwt_claims_inspector.py` | OIDC JWT Claims Inspector, iss, aud, sub, email, exp |
| `code_12_idc_trusted_token_issuer_setup.py` | Trusted Token Issuer, OIDC_JWT, OpenID Discovery, ExternalId |
| `code_13_oauth_custom_managed_app_creator.py` | Customer Managed OAuth 2.0 App, Audience Claim, Portal Hidden |
| `code_14_bootstrap_iam_principal_restrictor.py` | Bootstrap IAM Role Principal Lock, Least Privilege Actor Policy |
| `code_15_trusted_identity_propagation_binder.py` | Trusted Identity Propagation, TIP, qbusiness:conversations:access |
| `code_16_tip_six_point_diagnostic_auditor.py` | Six-Point TIP Pre-Flight Diagnostic Auditor, Well-Known URI |
| `code_17_sts_token_exchange_session_broker.py` | CreateTokenWithIAM, STS AssumeRole, ProvidedContexts |
| `code_18_q_business_chatsync_tip_client.py` | Amazon Q Business ChatSync API, Identity-Enhanced Session |
| `code_19_cdk_tip_role_pair_stack.py` | CDK AssetsStack, BootstrapRole, IdentityEnhancedRole, sts:SetContext |
| `code_20_oidc_token_refresh_timer_guard.py` | Single-Use JWT Replay Guard, SHA-256 Ledger, 60s Refresh Timer |
| `code_21_master_genai_idc_teardown.py` | Reverse-Order Master Teardown Kill-Switch, CloudFormation Cleanup |
