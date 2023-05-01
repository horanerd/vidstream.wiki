Este é um exemplo de uso do software open source que esta sendo traduzido para versão pt-br (Versão de teste alpha)
Criação de servidor.

Para utilizar o software será necessário seguir os passos abaixo e iniciar em um servidor via docker ou via cloud. também é possível seu uso via aws e google cloud seguindo a documentação de ambos para sistema python.

from vidstream import StreamingServer

server = StreamingServer('127.0.0.1', 9999)
server.start_server()

# Other Code

# When You Are Done
server.stop_server()
Creating A Client

from vidstream import CameraClient
from vidstream import VideoClient
from vidstream import ScreenShareClient

# Choose One
client1 = CameraClient('127.0.0.1', 9999)
client2 = VideoClient('127.0.0.1', 9999, 'video.mp4')
client3 = ScreenShareClient('127.0.0.1', 9999)

client1.start_stream()
client2.start_stream()
client3.start_stream()