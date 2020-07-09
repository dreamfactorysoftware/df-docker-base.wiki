1. Start by cloning the repo: `git clone https://github.com/dreamfactorysoftware/df-docker-base.git`

2. Checkout a branch: `git checkout -b <branch_name>`

3. Make your changes and please provide comments in the file highlighting what has changed.

4. Add, commit, and push your changes to your branch.

5. Once the branch has been merged to master, you will want to clone the image from [Dockerhub](https://hub.docker.com/repository/docker/dreamfactorysoftware/df-base-img): `docker pull dreamfactorysoftware/df-base-img`

6. List the images to obtain the image id:
`docker images`

7. Tag the image:
`docker tag <image_id> dreamfactorysoftware/df-base-img:<image_tag>`
Full example `docker tag d2e8057f3349 dreamfactorysoftware/df-base-img:php7.3`

8. Push the image to Dockerhub:
`docker push dreamfactorysoftware/df-base-img`