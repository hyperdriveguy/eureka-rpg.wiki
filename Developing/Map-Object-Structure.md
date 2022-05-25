# How Tiled Map Objects are stored

Tiled objects are *named tuples*.

Example Tiled Objects:
```python
[
    TiledObject(
        shape=[[736.091, -64], [768.091, -64], [768.091, -96.0909], [736.091, -96.0909]],
        properties={
            'afterbattle': "That was good tussle. I'll leave you alone for now.",
            'battle': 'cactus',
            'done': False,
            'prebattle': 'Woah buddy! You know better than to touch a cactus!\nYeah, I talk. So what? You wanna fight?',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[832.091, -32], [864.091, -32], [864.091, -64.0909], [832.091, -64.0909]],
        properties={
            'afterbattle': "That was good tussle. I'll leave you alone for now.",
            'battle': 'cactus',
            'done': False,
            'prebattle': 'Woah buddy! You know better than to touch a cactus!\nYeah, I talk. So what? You wanna fight?',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[832.091, -352], [864.091, -352], [864.091, -384.0909], [832.091, -384.0909]],
        properties={
            'afterbattle': "That was good tussle. I'll leave you alone for now.",
            'battle': 'cactus',
            'done': False,
            'prebattle': 'Woah buddy! You know better than to touch a cactus!\nYeah, I talk. So what? You wanna fight?',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[608.091, -224], [640.091, -224], [640.091, -256.0909], [608.091, -256.0909]],
        properties={
            'afterbattle': "That was good tussle. I'll leave you alone for now.",
            'battle': 'cactus',
            'done': False,
            'prebattle': 'Woah buddy! You know better than to touch a cactus!\nYeah, I talk. So what? You wanna fight?',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[416, -448], [448, -448], [448, -480.0909], [416, -480.0909]],
        properties={
            'afterbattle': "That was good tussle. I'll leave you alone for now.",
            'battle': 'cactus',
            'done': False,
            'prebattle': 'Woah buddy! You know better than to touch a cactus!\nYeah, I talk. So what? You wanna fight?',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[512.091, -640], [544.091, -640], [544.091, -672.0909], [512.091, -672.0909]],
        properties={
            'afterbattle': "That was good tussle. I'll leave you alone for now.",
            'battle': 'cactus',
            'done': False,
            'prebattle': 'Woah buddy! You know better than to touch a cactus!\nYeah, I talk. So what? You wanna fight?',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[832.091, -672], [864.091, -672], [864.091, -704.0909], [832.091, -704.0909]],
        properties={
            'afterbattle': "That was good tussle. I'll leave you alone for now.",
            'battle': 'cactus',
            'done': False,
            'prebattle': 'Woah buddy! You know better than to touch a cactus!\nYeah, I talk. So what? You wanna fight?',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[832, -896], [864, -896], [864, -928.0909], [832, -928.0909]],
        properties={
            'afterbattle': "That was good tussle. I'll leave you alone for now.",
            'battle': 'cactus',
            'done': False,
            'prebattle': 'Woah buddy! You know better than to touch a cactus!\nYeah, I talk. So what? You wanna fight?',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[800, 0], [832, 0], [832, -32], [800, -32]],
        properties={
            'type': 'warp',
            'warp': 'Cave, 320, 448'
        },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[192, -512], [224, -512], [224, -544.0909], [192, -544.0909]],
        properties={
            'afterbattle': 'Guhh...',
            'battle': 'zombie',
            'done': False,
            'prebattle': 'ARSRSRSRSGGGG!',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[128, -320], [160, -320], [160, -352.0909], [128, -352.0909]],
        properties={
            'afterbattle': 'Guhh...',
            'battle': 'zombie',
            'done': False,
            'prebattle': 'ARSRSRSRSGGGG!',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[256, -256], [288, -256], [288, -288.0909], [256, -288.0909]],
        properties={
            'afterbattle': 'Guhh...',
            'battle': 'zombie',
            'done': False,
            'prebattle': 'ARSRSRSRSGGGG!',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[128, -192], [160, -192], [160, -224.0909], [128, -224.0909]],
        properties={
            'afterbattle': 'Guhh...',
            'battle': 'zombie',
            'done': False,
            'prebattle': 'ARSRSRSRSGGGG!',
            'type': 'battle'
            },
        name='',
        type=''
    ),
    TiledObject(
        shape=[[32, -352], [64, -352], [64, -384.0909], [32, -384.0909]],
        properties={
            'afterbattle': 'Guhh...',
            'battle': 'zombie',
            'done': False,
            'prebattle': 'ARSRSRSRSGGGG!', 'type': 'battle'
            },
        name='',
        type=''
    )
]
```