# Base36 编码（可逆，短字符串）


今天有个方案是需要把一个用户的id和type作为组成一个值给前端，前端下次在请求链接上带上这个参数，那个接口可以解析出原来的参数值。

### **原理**

- 直接将 `user_id` 和 `user_type` 组合成一个整数（可逆）。
- 使用 **Base36**（0-9 + a-z）进行编码，确保长度短且可解码。

# Code

## 使用 AES加密和 Base36 hash

```java
import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;

/**
 * AES + Base62 编码工具类
 * 作用：使用 AES 加密 userId 和 userType，并转换为 10 位的 Base62 编码字符串
 */
public class AESBase62Util {
    private static final String AES_ALGORITHM = "AES"; // AES 加密算法
    private static final String SECRET_KEY = "MySecretKey12345"; // 16 字节密钥（AES-128）

    /**
     * 加密 userId 和 userType，并返回 10 位 Base62 编码字符串
     * @param userId 用户 ID
     * @param userType 用户类型
     * @return 加密后的 10 位字符串
     * @throws Exception 可能的加密异常
     */
    public static String encrypt(Long userId, int userType) throws Exception {
        // 1. 组合 userId 和 userType，格式："123456-1"
        String data = userId + "-" + userType;

        // 2. 使用 AES 进行加密
        byte[] encryptedBytes = encryptAES(data, SECRET_KEY);

        // 3. 使用 Base62 编码，并截取前 10 位（确保长度固定）
        return Base62.encode(encryptedBytes).substring(0, 10);
    }

    /**
     * 解密 Base62 编码的字符串，返回 userId 和 userType 的原始字符串
     * @param encryptedData 经过加密的 Base62 字符串
     * @return 原始 userId 和 userType（格式："123456-1"）
     * @throws Exception 可能的解密异常
     */
    public static String decrypt(String encryptedData) throws Exception {
        // 1. Base62 解码，转换回 AES 加密后的字节数组
        byte[] decodedBytes = Base62.decode(encryptedData);

        // 2. AES 解密，获取原始数据
        return decryptAES(decodedBytes, SECRET_KEY);
    }

    /**
     * 使用 AES 加密数据
     * @param data 要加密的字符串
     * @param key 加密密钥
     * @return 加密后的字节数组
     * @throws Exception 可能的加密异常
     */
    private static byte[] encryptAES(String data, String key) throws Exception {
        Cipher cipher = Cipher.getInstance(AES_ALGORITHM); // 获取 AES 加密实例
        SecretKeySpec secretKey = new SecretKeySpec(key.getBytes(StandardCharsets.UTF_8), AES_ALGORITHM); // 生成密钥
        cipher.init(Cipher.ENCRYPT_MODE, secretKey); // 初始化为加密模式
        return cipher.doFinal(data.getBytes(StandardCharsets.UTF_8)); // 加密数据并返回
    }

    /**
     * 使用 AES 解密数据
     * @param data 加密后的字节数组
     * @param key 解密密钥
     * @return 解密后的字符串
     * @throws Exception 可能的解密异常
     */
    private static String decryptAES(byte[] data, String key) throws Exception {
        Cipher cipher = Cipher.getInstance(AES_ALGORITHM); // 获取 AES 解密实例
        SecretKeySpec secretKey = new SecretKeySpec(key.getBytes(StandardCharsets.UTF_8), AES_ALGORITHM); // 生成密钥
        cipher.init(Cipher.DECRYPT_MODE, secretKey); // 初始化为解密模式
        return new String(cipher.doFinal(data), StandardCharsets.UTF_8); // 解密数据并返回字符串
    }
}

```

### **📌 代码解析**

1. **`encrypt(Long userId, int userType)`**
    - 将 `userId` 和 `userType` 拼接成字符串。
    - 使用 **AES 加密** 该字符串，得到二进制数据。
    - 用 **Base62 编码** 转换数据，并截取前 **10 位** 作为最终加密结果。
2. **`decrypt(String encryptedData)`**
    - 先使用 **Base62 解码**，得到 AES 加密的原始数据。
    - 然后用 **AES 解密**，还原出 `userId-userType` 字符串。
3. **`encryptAES(String data, String key)`**
    - 使用 **AES 算法** 对字符串加密，返回 **字节数组**。
4. **`decryptAES(byte[] data, String key)`**
    - 通过 **AES 解密** 字节数组，恢复原始字符串。

---

### **⚠️ 需要注意的点**

1. **密钥长度**
    - `AES-128` 需要 **16 字节** 的密钥，所以 `SECRET_KEY` 必须是 16 个字符。
    - 如果要使用 `AES-256`，密钥长度需要 **32 字节**（但 Java 默认不支持 256 以上的密钥，需要安装 JCE 扩展）。
2. **Base62 编码库**
    - `Base62.encode` 需要一个 Base62 编码库，例如：
        - `org.apache.commons.codec.binary.Base32`
        - `com.github.obydev.base62`
3. **加密结果长度**
    - `AES` 加密后数据长度通常大于 10 位，所以 `substring(0, 10)` 可能会 **截断数据**，导致解密失败。
    - 解决方案：
        - 使用更短的 **Base36 编码**（比 Base62 长度更短）。
        - 或者不限制 **10 位长度**，而是允许 **动态长度**。

---

### **✅ 适用场景**

- 适合需要 **可逆加密**（可以解密回 `userId` 和 `userType`）的应用。
- 适合 **短码生成**，但需要保证 Base62 处理后的字符串不丢失数据。

## 不需要加密使用 Base62 hash

```java
import java.math.BigInteger; // 导入BigInteger类，用于处理大整数运算

public class Base36Converter {

    // 编码方法：将用户ID和用户类型编码为一个Base36字符串
    public static String encode(Long userId, int userType) {
        // 将用户ID左移8位，腾出低8位空间用于存储用户类型
        BigInteger combined = BigInteger.valueOf(userId).shiftLeft(8)
                // 使用位或操作将用户类型存储到低8位
                .or(BigInteger.valueOf(userType));
        // 将组合后的BigInteger转换为Base36字符串
        return combined.toString(36);
    }

    // 解码方法：将Base36字符串解码为用户ID和用户类型
    public static long[] decode(String encoded) {
        // 将Base36字符串解析为BigInteger
        BigInteger combined = new BigInteger(encoded, 36);
        // 右移8位，提取用户ID
        long userId = combined.shiftRight(8).longValue();
        // 使用掩码0xFF（255）提取低8位，得到用户类型
        int userType = combined.and(BigInteger.valueOf(255)).intValue();
        // 返回解码后的用户ID和用户类型
        return new long[]{userId, userType};
    }

    // 主方法：测试编码和解码功能
    public static void main(String[] args) {
        // 定义一个用户ID和用户类型
        long userId = 123456789012345L;
        int userType = 2;

        // 调用encode方法对用户ID和用户类型进行编码
        String encoded = encode(userId, userType);
        System.out.println("Encoded: " + encoded);  // 输出编码后的Base36字符串（通常为10位左右）

        // 调用decode方法对编码后的字符串进行解码
        long[] decoded = decode(encoded);
        System.out.println("Decoded userId: " + decoded[0] + ", userType: " + decoded[1]);
    }
}
```

### 代码功能概述：

1. **编码**：
    - 将用户ID和用户类型组合成一个`BigInteger`。
    - 用户ID左移8位，腾出低8位空间存储用户类型。
    - 使用位或操作将用户类型存储到低8位。
    - 将组合后的`BigInteger`转换为Base36字符串。
2. **解码**：
    - 将Base36字符串解析为`BigInteger`。
    - 右移8位提取用户ID。
    - 使用掩码`0xFF`（255）提取低8位，得到用户类型。
3. **主方法**：
    - 测试编码和解码功能，确保它们能够正确工作。

### 关键点：

- **左移和右移**：
    - `shiftLeft(8)`：将用户ID左移8位，腾出低8位空间。
    - `shiftRight(8)`：将组合值右移8位，提取用户ID。
- **位或操作**：
    - `or(BigInteger.valueOf(userType))`：将用户类型存储到低8位。
- **掩码操作**：
    - `and(BigInteger.valueOf(255))`：提取低8位，得到用户类型。
- **Base36编码**：
    - `toString(36)`：将`BigInteger`转换为Base36字符串。
    - `new BigInteger(encoded, 36)`：将Base36字符串解析为`BigInteger`。

### 示例运行：

- 输入：
    - `userId = 123456789012345L`
    - `userType = 2`
- 编码结果：一个10位左右的Base36字符串（如`"1nj2v3j4p"`）。
- 解码结果：还原为原始的`userId`和`userType`。

## 可逆的自定义映射（轻量级加解密）

```java
public class SimpleReversibleHash {

    // 定义一个常量偏移量，用于在编码时增加一个固定的值
    private static final int SHIFT = 137; // 任意选择的偏移量

    // 定义一个常量乘数，用于在编码时乘以用户ID
    private static final int MULTIPLIER = 31; // 互质数作为乘数

    // 编码方法：将用户ID和用户类型编码为一个长整型数值
    public static long encode(Long userId, int userType) {
        // 编码公式：userId * MULTIPLIER + (userType + SHIFT)
        // 通过乘以MULTIPLIER和加上SHIFT，确保编码后的值与原始值不同
        return (userId * MULTIPLIER) + (userType + SHIFT);
    }

    // 解码方法：将编码后的长整型数值解码为用户ID和用户类型
    public static long[] decode(long encodedValue) {
        // 解码公式：(encodedValue - SHIFT) / MULTIPLIER 得到 userId
        long userId = (encodedValue - SHIFT) / MULTIPLIER;

        // 解码公式：(encodedValue - SHIFT) % MULTIPLIER 得到 userType
        int userType = (int) ((encodedValue - SHIFT) % MULTIPLIER);

        // 返回解码后的用户ID和用户类型
        return new long[]{userId, userType};
    }

    // 主方法：测试编码和解码功能
    public static void main(String[] args) {
        // 定义一个用户ID和用户类型
        long userId = 123456789012345L;
        int userType = 2;

        // 调用encode方法对用户ID和用户类型进行编码
        long encoded = encode(userId, userType);
        System.out.println("Encoded: " + encoded);

        // 调用decode方法对编码后的值进行解码
        long[] decoded = decode(encoded);
        System.out.println("Decoded userId: " + decoded[0] + ", userType: " + decoded[1]);
    }
}
```

### 代码功能概述：

- **编码**：将用户ID和用户类型通过简单的数学运算（乘法和加法）转换为一个长整型数值。
- **解码**：通过逆运算（减法和除法）将编码后的长整型数值还原为用户ID和用户类型。
- **主方法**：测试编码和解码的功能，确保它们能够正确工作。

### 关键点：

- **SHIFT** 和 **MULTIPLIER** 是编码和解码过程中的关键参数，确保编码后的值与原始值不同，并且能够通过逆运算还原。
- **encode** 方法通过乘法和加法生成编码值。
- **decode** 方法通过减法和除法还原原始值。

