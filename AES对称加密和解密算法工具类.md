

# Code
```java
import javax.crypto.Cipher;
import javax.crypto.spec.*;
import java.security.SecureRandom;
import java.util.Base64;
/**
 * AES工具类 eg.
 * <blockquote><pre>
 *    // 获取IV偏移量
 *   String iv = AESUtils.generateIVAsString();
 *   // securityKey一般也定义为16、32位的无特殊字符的字符串，
 *   String encryptData = AESUtils.encrypt(data, securityKey, AESUtils.getIVFromString(iv));
 * </pre></blockquote>
 * 
 * @author kai.zhang
 */
public class AESUtils {

    private AESUtils() {
    }

    // 生成16字节的IV并转换为Base64字符串
    public static String generateIVAsString() {
        byte[] iv = new byte[16];
        SecureRandom secureRandom = new SecureRandom();
        secureRandom.nextBytes(iv);
        return Base64.getUrlEncoder().encodeToString(iv);  // 使用URL安全的Base64编码
    }

    // 将Base64字符串的IV转换回IvParameterSpec
    public static IvParameterSpec getIVFromString(String ivString) {
        byte[] iv = Base64.getUrlDecoder().decode(ivString);
        return new IvParameterSpec(iv);
    }

    // AES加密方法 (带有IV)
    public static String encrypt(String data, String key, IvParameterSpec iv) throws Exception {
        Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");
        SecretKeySpec secretKey = new SecretKeySpec(key.getBytes(), "AES");
        cipher.init(Cipher.ENCRYPT_MODE, secretKey, iv);
        byte[] encryptedData = cipher.doFinal(data.getBytes());
        return Base64.getUrlEncoder().encodeToString(encryptedData);  // 使用URL安全的Base64编码
    }

    // AES解密方法 (带有IV)
    public static String decrypt(String encryptedData, String key, IvParameterSpec iv) throws Exception {
        Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");
        SecretKeySpec secretKey = new SecretKeySpec(key.getBytes(), "AES");
        cipher.init(Cipher.DECRYPT_MODE, secretKey, iv);
        byte[] decodedData = Base64.getUrlDecoder().decode(encryptedData);
        byte[] decryptedData = cipher.doFinal(decodedData);
        return new String(decryptedData);
    }
}

```