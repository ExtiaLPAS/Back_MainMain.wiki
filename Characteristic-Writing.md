Example send to play a video : 


<pre><code>device.writeCharacteristicWithResponseForService(  
    serviceUUID: 00000002-0000-49ad-a3a2-d74bf3958bcf,  
    characteristicUUID: 00000002-0001-49ad-a3a2-d74bf3958bcf,  
    valueBase64: 'nomdufilm.mp4'.Base64,  
): Promise&lt;Characteristic>
</code></pre>