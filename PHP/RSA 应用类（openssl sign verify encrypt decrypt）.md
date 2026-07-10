# RSA 应用类（openssl sign verify encrypt decrypt）

```php
class RSA
{
    protected $privateKeyFile;
    protected $publicKeyFile;

    public function __construct($privateKeyFile, $publicKeyFile)
    {
        $this->privateKeyFile = $privateKeyFile;
        $this->publicKeyFile  = $publicKeyFile;
    }

    public function sign($data, $code = 'base64')
    {
        $signature = '';
        if (openssl_sign($data, $signature, $this->getPriKey())) {
            return $this->encode($signature, $code);
        }

        return $signature;
    }

    public function verify($data, $sign, $code = 'base64')
    {
        $result = false;

        $sign = $this->decode($sign, $code);
        if ($sign !== false) {
            switch (openssl_verify($data, $sign, $this->getPubKey())) {
                case 1:
                    $result = true;
                    break;
                case 0:
                case -1:
                default:
                    $result = false;
                    break;
            }
        }

        return $result;
    }

    public function encrypt($data, $code = 'base64')
    {
        $result = '';
        if (openssl_public_encrypt($data, $result, $this->getPubKey())) {
            return $this->encode($result, $code);
        }

        return '';
    }

    public function decrypt($data, $code = 'base64')
    {
        $result = '';
        $data   = $this->decode($data, $code);
        if (openssl_private_decrypt($data, $result, $this->getPriKey())) {
            return $result;
        }

        return '';
    }

    private function getPubKey()
    {
        $content = file_get_contents($this->publicKeyFile);
        if ($content) {
            return openssl_get_publickey($content);
        }

        return null;
    }

    private function getPriKey()
    {
        $content = file_get_contents($this->privateKeyFile);
        if ($content) {
            return openssl_get_privatekey($content);
        }

        return null;
    }

    public static function encode($data, $code = 'base64')
    {
        switch (strtolower($code)) {
            case 'base64':
                $data = base64_encode('' . $data);
                break;
            case 'hex':
                $data = bin2hex($data);
                break;
            case 'bin':
            default:
                break;
        }

        return $data;
    }

    public static function decode($data, $code = 'base64')
    {
        switch (strtolower($code)) {
            case 'base64':
                $data = base64_decode($data);
                break;
            case 'hex':
                $data = self::hex2bin($data);
                break;
            case 'bin':
            default:
                break;
        }

        return $data;
    }

    public static function hex2bin($data)
    {
        return $data != false && preg_match('/^[0-9a-fA-F]+$/i', $data) ? pack("H*", $data) : false;
    }
}

```
