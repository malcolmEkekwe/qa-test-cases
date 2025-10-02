# Test Cases for Profile Settings

| Test Case ID | Description | Steps | Expected Result | Priority |
| --- | --- | --- | --- | --- |
| TC_PROFILE_001 | Verify user can update profile information | 1. Navigate to profile settings
2. Update address and phone number
3. Save changes | Profile updated success message displayed | Medium |
| TC_PROFILE_002 | Verify password change requires current password | 1. Go to profile settings
2. Attempt to change password without entering current password
3. Submit | Error displayed: Current password required | Medium |