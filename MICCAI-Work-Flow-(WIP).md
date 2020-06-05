///////////////////////////////////////////////////////////////////////////////////////////////

export HOST_IP=$(ip route | grep -v docker | awk '{if(NF==11) print $9}')
export HOST_PORT=8000

alias pfurl='docker run --rm --name pfurl fnndsc/pfurl'
///////////////////////////////////////////////////////////////////////////////////////////////


docker run --rm -v /tmp/json:/json sandip117/pl-test_data_generator test_data_generator.py --savejson /json

http -a cubeadmin:cubeadmin1234 -f POST http://${HOST_IP}:8010/api/v1/ dock_image=sandip117/pl-test_data_generator descriptor_file@/tmp/json/Test_data_generator.json public_repo=https://github.com/sandip117/pl-test_data_generator name=test_data_generator 







///////////////////////////////////////////////////////////////////////////////////////////////

pfurl --verb POST --raw --http ${HOST_IP}:5010/api/v1/cmd \
      --jsonwrapper 'payload' --msg \
 '{  "action": "DBctl",
         "meta": {
                 "do":     "clear"
         }
 }' --quiet --jsonpprintindent 4

//////////////////////////////////////////////////////////////////////////////////////////////

pfurl --auth chris:chris1234 --verb POST                          \
      --http ${HOST_IP}:${HOST_PORT}/api/v1/plugins/13/instances/ \
      --content-type application/vnd.collection+json              \
      --jsonwrapper 'template' --msg '
{"data":
    [{"name":"dir",
      "value":"/usr/src/data"}
    ]
}' \
--quiet --jsonpprintindent 4

/////////////////////////////////////////////////////////////////////////////////////////////

pfurl --auth chris:chris1234                               \
      --verb GET                                           \
      --http ${HOST_IP}:${HOST_PORT}/api/v1/plugins/instances/1/   \
      --content-type application/vnd.collection+json       \
      --quiet --jsonpprintindent 4

/////////////////////////////////////////////////////////////////////////////////////////////


pfurl --auth chris:chris1234                               \
      --verb GET                                           \
      --http ${HOST_IP}:${HOST_PORT}/api/v1/1/files/       \
      --content-type application/vnd.collection+json       \
      --quiet --jsonpprintindent 4


//////////////////////////////////////////////////////////////////////////////////////////////

docker run --rm -v /tmp/json:/json aiwc/classification_test classification_test.py --savejson /json



http -a cubeadmin:cubeadmin1234 -f POST http://${HOST_IP}:8010/api/v1/ dock_image=aiwc/classification_test descriptor_file@/tmp/json/classification_test.json public_repo=https://github.com/aichung/pl-classification_test name=classification_test



///////////////////////////////////////////////////////////////////////////////////////////

http -a chris:chris1234 POST http://${HOST_IP}:8000/api/v1/plugins/13/instances/ \
Content-Type:application/vnd.collection+json \
Accept:application/vnd.collection+json \
template:='{"data":
    [
     {"name":"previous_id",
      "value":"1"}
    ]
}'

/////////////////////////////////////////////////////////////////////////////////////////////

pfurl --auth chris:chris1234                               \
      --verb GET                                           \
      --http ${HOST_IP}:${HOST_PORT}/api/v1/plugins/instances/2/   \
      --content-type application/vnd.collection+json       \
      --quiet --jsonpprintindent 4



/////////////////////////////////////////////////////////////////////////////////////////////

pfurl --auth chris:chris1234                               \
      --verb GET                                           \
      --http ${HOST_IP}:${HOST_PORT}/api/v1/plugins/instances/2/files/       \
      --content-type application/vnd.collection+json       \
      --quiet --jsonpprintindent 4


/////////////////////////////////////////////////////////////////////////////////////////////

docker run --rm -v /tmp/json:/json aiwc/cni_challenge_evaluation cni_challenge_evaluation.py --savejson /json



http -a cubeadmin:cubeadmin1234 -f POST http://${HOST_IP}:8010/api/v1/ dock_image=aiwc/cni_challenge_evaluation descriptor_file@/tmp/json/cni_challenge_evaluation.json public_repo=https://github.com/aichung/pl-cni_challenge_evaluation name=cni_challenge_evaluation


/////////////////////////////////////////////////////////////////////////////////////////////

http -a chris:chris1234 POST http://${HOST_IP}:8000/api/v1/plugins/14/instances/ \
Content-Type:application/vnd.collection+json \
Accept:application/vnd.collection+json \
template:='{"data":
    [
     {"name":"previous_id",
      "value":"2"}
    ]
}'


///////////////////////////////////////////////////////////////////////////////////////////////

pfurl --auth chris:chris1234                               \
      --verb GET                                           \
      --http ${HOST_IP}:${HOST_PORT}/api/v1/plugins/instances/3/   \
      --content-type application/vnd.collection+json       \
      --quiet --jsonpprintindent 4


//////////////////////////////////////////////////////////////////////////////////////////////


pfurl --auth chris:chris1234                               \
      --verb GET                                           \
      --http ${HOST_IP}:${HOST_PORT}/api/v1/plugins/instances/3/files/       \
      --content-type application/vnd.collection+json       \
      --quiet --jsonpprintindent 4

