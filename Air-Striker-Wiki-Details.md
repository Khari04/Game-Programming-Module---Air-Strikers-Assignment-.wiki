**GAME:** Air Striker

**Developer:** Mekhari

**Software:** Unity

**Description:** The game that I made is a 2D shooting arcade game that allows the player to control a jet and shoot bullets, but unfortunately, I have run into technical difficulties and had trouble fixing the code to make the bullet come out of the ship.
 
**SPRITES**

<img width="702" height="501" alt="image" src="https://github.com/user-attachments/assets/89b09f86-f6f4-41c2-8a92-a37019a18772" />




<img width="593" height="610" alt="image" src="https://github.com/user-attachments/assets/2729f789-32dd-4498-93ad-a06a87d38d2e" />





<img width="711" height="314" alt="image" src="https://github.com/user-attachments/assets/0cd67636-29e1-4b96-ac13-02af76d6875d" />


These are the sprites that I made in Adobe Photoshop. The first sprite is a blue fighter jet, the second sprite is rocks, and the third sprite is a yellow bullet, which are obstacles that follow the jet as the player dodges them or shoots them. I did have technical issues trying to destroy the rock after the bullet collided, but this was my original plan.


**Coding: Player Movement**

<img width="807" height="501" alt="image" src="https://github.com/user-attachments/assets/ad9413d6-7a85-4614-a575-d92556ecf70c" />



<img width="858" height="682" alt="image" src="https://github.com/user-attachments/assets/49d555f4-1d49-4652-a802-9617952f4a9f" />


For this code, I have used MovY = Input.GetAxis("Vertical");
MovX = Input.GetAxis("Horizontal"); for the player to control the jet with WASD or Arrow Keys.

I also used "rb.rotation += MovY * RotationControl *(rb.linearVelocity.magnitude/ speed);" so the jet can do a 360-degree rotation at the right speed.

I had difficulties trying to move the jet with WASD, as it was inverted at first, but the problem is solved.



**Coding: Camera Follow**


<img width="844" height="511" alt="image" src="https://github.com/user-attachments/assets/c68b028b-9bef-4ddb-9aaf-919600d0849d" />

For this code, I used Vector3 camPos = transform.position;
"Vector3 desiredPos = player.transform.position;

Vector3 smoothedPos = Vector3.Lerp(camPos, desiredPos, 0.125f);

transform.position = new Vector3(smoothedPos.x, transform.position.y, transform.position.z);" to let the camera follow the player when the jet moves to different areas.



**Coding: Rock Follows Player**

<img width="993" height="364" alt="image" src="https://github.com/user-attachments/assets/d1995d71-5c16-484e-b677-865eb057dce7" />


For this code, I used  "player = GameObject.FindGameObjectWithTag("Player");" to signal the rocks, and I used "transform.position = Vector2.MoveTowards(transform.position, player.transform.position, speed * Time.deltaTime);" to position the rocks towards the player. Unfortunately, I couldn't figure out the code to destroy the player when the rocks collide with the jet, but that was the plan.


**Coding: bullets**

<img width="826" height="442" alt="image" src="https://github.com/user-attachments/assets/2db71d98-07ef-42a7-9df5-6fbf5469b6de" />

this code, I was having issues, but I've put Destroy(gameObject, lifetime);" to destroy the jet and for Void Update I used "transform.Translate(Vector3.up * speed * Time.deltaTime);" for the speed of the bullet, then I used another code for Private Void, which is "Destroy(gameObject);" that makes the bullet have a destructible feature for anything that collides with the bullets, such as the rocks. The real issue is the bullet coming out of the jet, which was the problem.


**Coding: Player shoots**


<img width="791" height="816" alt="image" src="https://github.com/user-attachments/assets/c1bc1845-a9d0-4c5b-b857-bdf0fae94932" />


In this code, I used [SerializeField]
public GameObject bulletPrefab;

[SerializeField]
public GameObject bulletSpeed;

public Transform firePoint;
public float fireRate = 0.25f;

private bool _fireContinuously;

private float nextFireTime = 0f; then for void update, used if (Input.GetButtonDown("Fire") && Time.time >= nextFireTime)
{
    Shoot();
    nextFireTime = Time.time + fireRate;
}
if (_fireContinuously)
{
    FireBullet();
} for the bullet fire rate, but I had trouble with this code, which led me to change my idea within the gameplay.


**What the game looks like**
 

https://github.com/user-attachments/assets/42afe483-8ee3-477b-b101-62aa933b0fe1



**WHAT I NEED TO IMPROVE**

For future projects, I will need to focus on the different techniques in code languages that can be beneficial for the next game development in Unity and look at more helpful videos to assist me if I'm not familiar with some codes.